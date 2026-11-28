# Documentación de Implementación - Migración de Mini-IMDb a Kubernetes

En este documento resumimos paso a paso cómo pasamos nuestro proyecto **Mini-IMDb** (que al principio corría en una sola computadora con Docker Compose) a un clúster en **Kubernetes (K3s)** usando herramientas de automatización, mensajería, monitoreo y seguridad.

La idea fue ir probando todo primero en local por fases y al final levantarlo en dos computadoras reales.

---

## Resumen de fases

| Fase | Qué se hizo | Estado |
| :--- | :--- | :--- |
| Fase 0 | Ajustar Dockerfiles, variables de entorno y rutas de estado (`/healthz` y `/readyz`) | Completada |
| Fase 1 | Crear el clúster K3s con Terraform | Completada |
| Fase 2 | Pasar la app y las bases de datos a Kubernetes | Completada |
| Fase 3 | Agregar colas de mensajes con RabbitMQ y un Worker | Completada |
| Fase 4 | Automatizar revisiones y publicación de imágenes con GitHub Actions | Completada |
| Fase 5 | Despliegue automático desde GitHub con FluxCD | Completada |
| Fase 6 | Monitoreo y trazas con OpenTelemetry y Grafana LGTM | Completada |
| Fase 7 | Seguridad básica del clúster y Wazuh | Completada |
| Fase 8 | Pruebas básicas de recuperación, guías y despliegue en 2 laptops | Completada |

---

## Fase 0: Preparación de los contenedores

Antes de subir el proyecto a Kubernetes tuvimos que hacer algunos cambios a la **API (Node.js)** y al **Frontend (Nginx)** para que no dieran problemas:

- **No correr como `root`:** en los `Dockerfile` de la API y del frontend configuramos usuarios sin permisos de administrador (`USER node` en la API y la imagen `nginx-unprivileged` en el puerto `8080` para el web).
- **Rutas de estado (`/healthz` y `/readyz`):** Kubernetes necesita saber dos cosas: si la app sigue viva (`/healthz`, solo revisa que el servidor responda) y si ya puede recibir tráfico (`/readyz`, revisa que MariaDB, MongoDB y Redis estén conectados). Dejamos el `/health` original para no romper lo que ya teníamos en Docker Compose y Nagios.
- **Quitar IPs fijas:** antes Nginx apuntaba a una IP fija (`172.31.0.250:8080`). Como en Kubernetes las IPs cambian, pasamos la configuración a variables de entorno y nombres internos de servicio (como `http://api:8080`).
- **Imágenes en GitHub:** usamos GitHub Container Registry (GHCR) para guardar las imágenes de la API, el frontend y después el worker.

Lo que más nos ayudó en esta fase fue separar `/healthz` de `/readyz`, porque así Kubernetes no reinicia la API en bucle si alguna base de datos tarda un poco en arrancar.

---

## Fase 1: Clúster K3s con Terraform

Para no instalar todo a mano ni quedarnos sin RAM corriendo 3 máquinas virtuales pesadas en local, usamos **K3s** (una versión ligera de Kubernetes) dentro de Docker usando **k3d**, y lo creamos con **Terraform** para tener la configuración guardada en código.

En `infra/terraform/` separamos la configuración en módulos pequeños (red, nodos K3s, almacenamiento/namespaces y preparación para Flux) y dos carpetas de entorno (`dev` y `prod`).

Comandos que usamos para levantarlo:

```bash
docker compose down
terraform -chdir=infra/terraform/envs/dev init
terraform -chdir=infra/terraform/envs/dev apply -auto-approve
kubectl get nodes -o wide
```

**Problemas que tuvimos:**
- Al instalar `k3d` con `winget`, tuvimos que buscar el ID exacto (`k3d.k3d`) porque el nombre corto no funcionaba.
- La primera vez que importamos imágenes locales al clúster dio un error `EOF` porque el nodo `server-0` todavía estaba terminando de arrancar. Solo esperamos a que los 3 nodos aparecieran en `Ready` y volvimos a correr el comando.

---

## Fase 2: Aplicación y bases de datos en Kubernetes

Aquí pasamos todo lo que estaba en Docker Compose (web, API, MariaDB, MongoDB y Redis) a archivos YAML de Kubernetes organizados con **Kustomize** (`deploy/base` y carpetas aparte para `dev` y `prod`).

Cambios principales:
- Quitamos HAProxy y Keepalived porque Kubernetes ya reparte el tráfico con sus **Services** y **Traefik** (que viene incluido en K3s) como entrada principal en `http://localhost/`.
- Agregamos límites de CPU/RAM, autoescalado básico (HPA) y reglas de red para que solo se comuniquen los servicios que realmente se necesitan (`web -> api -> bases de datos`).
- Como no se deben subir contraseñas a GitHub, hicimos un script (`scripts/sync-k8s-secrets.ps1`) que lee nuestro `.env` local y crea los `Secret` en Kubernetes.

**Problemas que tuvimos:**
- Al principio pusimos los 3 nodos como servidores, pero en WSL2 el disco se saturaba y el clúster se caía al descargar las bases de datos. Lo cambiamos en `dev` a **1 server y 2 agents**, y con eso quedó estable consumiendo cerca de 2 GB de RAM.
- MongoDB fallaba con error de autenticación al inicio porque la prueba de vida lo reiniciaba a los 25 segundos, antes de que terminara de crear el usuario admin. Subimos el tiempo inicial a 60 segundos y arrancó sin reinicios.

Al final comprobamos que el portal cargaba en `http://localhost/` y que los endpoints de películas (`/api/movies/top`) y reseñas funcionaban bien.

---

## Fase 3: Colas de mensajes con RabbitMQ y Worker

Agregamos **RabbitMQ** junto con un servicio nuevo llamado **`worker`** para no bloquear a la API en tareas que pueden hacerse en segundo plano:

1. **Guardar reseñas:** cuando alguien envía una reseña (`POST /api/movies/:code/reviews`), la API revisa que la película exista, manda el mensaje a la cola `reviews.created` y responde de inmediato `202 Accepted`. El `worker` lee esa cola y la guarda en MongoDB (evitando duplicados). Si un mensaje llega mal, se va a una cola de respaldo (`reviews.dlq`).
2. **Limpiar y recargar caché:** cuando se limpia la caché (`POST /api/cache/clear`), se manda un aviso para borrar Redis y otro para que el `worker` vuelva a cargar las películas desde MariaDB.

Probamos ambos flujos en vivo y verificamos que las reseñas aparecieran en MongoDB y que el caché se volviera a llenar solo.

---

## Fase 4: Automatización con GitHub Actions

Configuramos flujos en `.github/workflows/` para que GitHub revise el proyecto cada vez que hacemos push o un Pull Request:

- **`ci.yml`:** revisa que no haya errores de sintaxis en Node.js y Python, valida los archivos YAML de Kubernetes y escanea las imágenes Docker con Trivy para detectar vulnerabilidades graves.
- **`release.yml`:** construye y sube automáticamente las imágenes de `api`, `web` y `worker` a GitHub Container Registry (GHCR) cuando se actualiza `main` o se crea un tag de versión.
- **`terraform.yml`:** revisa el formato y la validez de los archivos de Terraform.

También activamos Dependabot para avisos de actualizaciones de dependencias.

---

## Fase 5: Despliegue con FluxCD

Instalamos **FluxCD** dentro del clúster para aplicar cambios desde GitHub sin tener que correr `kubectl apply` a mano cada vez.

Lo configuramos en `clusters/dev/` para que revise nuestra rama `main` cada minuto y despliegue las cosas en orden usando `dependsOn`: primero bases de datos, luego RabbitMQ y al final las aplicaciones (`web`, `api` y `worker`). También dejamos preparada la carpeta `clusters/prod/` apuntando a una rama `release`.

Los 4 pods de Flux quedaron corriendo sin errores y sin subir demasiado el consumo de RAM.

---

## Fase 6: Monitoreo con OpenTelemetry y Grafana LGTM

Para poder ver qué pasa dentro de la API y el worker (tiempos de respuesta, métricas y logs), desplegamos el contenedor todo-en-uno de **Grafana LGTM** en el namespace `observability`.

En la aplicación agregamos un archivo `tracing.js` (tanto en `application/` como en `worker/`) usando OpenTelemetry para enviar los datos hacia Grafana cuando está activa la variable de entorno correspondiente. También dejamos **Nagios** por fuera (`nagios/k3s-external.cfg`) solo para revisar que el sitio siga respondiendo externamente.

Tuvimos que subir un poco el límite de memoria de la API (`320Mi`) y el worker (`256Mi`) porque con el agente de telemetría se quedaban cortos de RAM y se reiniciaban.

---

## Fase 7: Seguridad básica y Wazuh

En esta parte hicimos dos cosas: endurecer un poco la configuración de Kubernetes e instalar **Wazuh** para monitorear eventos de seguridad.

- **En Kubernetes:** activamos la política de seguridad restringida en el namespace `mini-imdb` (para impedir pods con `root` o privilegios extra), creamos una cuenta de servicio sin permisos innecesarios, agregamos un límite de peticiones en Traefik (para evitar saturación) y dejamos listos los manifiestos base de TLS con `cert-manager`.
- **Wazuh:** desplegamos `wazuh-manager` en el namespace `security` y un `DaemonSet` de agentes para vigilar los logs y archivos importantes de cada nodo.

---

## Fase 8: Pruebas de recuperación, ajustes y guías

Hicimos una prueba sencilla borrando a mano un pod de la API mientras enviábamos peticiones a `/api/movies/top`. El servicio siguió contestando `HTTP 200` sin caerse y Kubernetes levantó un pod nuevo automáticamente.

**Problema de recursos en una sola laptop:**
Cuando ya estaba absolutamente todo encendido al mismo tiempo en una sola PC (con unos 7.6 GB de RAM asignados a Docker), el procesador se saturó y algunas pruebas de salud de MongoDB y Grafana empezaron a dar timeout. Para estabilizarlo:
- Bajamos el máximo de réplicas del autoescalado (3 para web/api y 2 para worker) y subimos el tiempo de espera de las pruebas de salud.
- Cambiamos la actualización de Grafana LGTM para que no levante dos copias a la vez.
- Dejamos `wazuh-manager` corriendo en local y dejamos los agentes listos para prenderse al repartir el clúster en dos computadoras.

---

## Despliegue real en 2 computadoras (Multipass y Tailscale)

Ya que todo funcionó en local, pasamos el clúster a un entorno distribuido real entre las laptops de los dos integrantes usando **Multipass** (para máquinas virtuales ligeras de Ubuntu) y **Tailscale** (para conectarlas como si estuvieran en la misma red local sin pelear con el Wi-Fi).

**Reparto de nodos:**
- **PC 1:** `k3s-server` (`100.90.112.118`) y `k3s-agent-1` (`100.93.230.14`).
- **PC 2:** `k3s-agent-2` (`100.69.238.46`).

![Captura de pantalla 1](https://i.ibb.co/nqXMhzyW/Screenshot-2026-11-26-174508.png)

**Pasos que seguimos:**
1. Creamos las 3 máquinas virtuales con Multipass repartiendo bien la RAM y CPU.
2. Instalamos Tailscale en las 3 VMs y las unimos a la misma red para que la PC 2 pudiera conectarse directo al servidor en la de PC 1.
3. Instalamos K3s como servidor en `k3s-server` y unimos los dos agentes con el token generado. Al final `kubectl get nodes` mostró los 3 nodos en `Ready`.
4. Cargamos los secretos y aplicamos los manifiestos; Kubernetes repartió los pods entre ambas computadoras.

**Detalles que tuvimos que corregir en el camino:**
- Al inicio las laptops estaban en cuentas distintas de Tailscale y no se veían; las unimos a la misma red privada y quedó listo.
- En las VMs nuevas con Ubuntu 26.04, MariaDB y MongoDB dieron problemas de permisos/arranque, así que ajustamos el usuario de ejecución de MongoDB y el motor de MariaDB hasta que levantaron sin reinicios.

![Captura de pantalla 2](https://i.ibb.co/G4mhw5HC/Screenshot-2026-11-26-174530.png)

Con los 3 nodos funcionando entre ambas laptops corrimos las pruebas de carga y de fallos; los resultados completos quedaron en [Reporte de pruebas de desempeño](https://github.com/dangwii/sistemadistribuido3capas/wiki/Reporte-de-Pruebas-de-Desempe%C3%B1o-en-K3s)

