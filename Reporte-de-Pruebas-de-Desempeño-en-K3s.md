# Reporte de Pruebas de Desempeño - Mini-IMDb en K3s

En este documento resumimos los resultados de las pruebas de carga (`scripts/load_test.py`) y de fallos (`scripts/k8s_chaos_monkey.py`) que corrimos sobre **Mini-IMDb** ya desplegado en nuestro clúster de **K3s** repartido en 2 computadoras conectadas con Tailscale.

---

## 1. Entorno de pruebas

- **Clúster:** K3s `v1.37.2+k3s1` en 3 máquinas virtuales con Ubuntu 26.04 (Multipass + Tailscale):
  - `k3s-server` (`100.90.112.118`) - PC 1: nodo principal, `mariadb`, `web` y `api`.
  - `k3s-agent-1` (`100.93.230.14`) - PC 1: `rabbitmq`, `redis`, `wazuh-manager`, `web` y `api`.
  - `k3s-agent-2` (`100.69.238.46`) - PC 2: `mongodb`, `lgtm` (Grafana), `worker`, `web`, `api` y `flux`.
- **Entrada:** Traefik en `http://10.97.0.6/` con límite de peticiones activado (`100 req/s` promedio y ráfagas de hasta `200`).

---

## 2. Pruebas de carga (`scripts/load_test.py`)

Comando usado:
```bash
python3 ./scripts/load_test.py --host http://10.97.0.6 --requests 500 --concurrency 20
```

![Captura 1](https://i.ibb.co/ds3bsksL/Screenshot-2026-11-26-174635.png)
![Captura 2](https://i.ibb.co/HfgpYGKJ/Screenshot-2026-11-26-174641.png)
![Captura 3](https://i.ibb.co/qLCvkG6P/Screenshot-2026-11-26-174647.png)
![Captura 4](https://i.ibb.co/RtXVGG9/Screenshot-2026-11-26-174653.png)

| Escenario | Ruta | Peticiones (hilos) | Tiempo | Req/s | p50 | p95 | Exitosas | Limitadas (429) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Portal web (Nginx) | `GET /` | 500 (20) | 0.77 s | 646.1 | 4.84 ms | 213.81 ms | 252 (50.4%) | 248 (49.6%) |
| 2. Top películas (caché Redis) | `GET /api/movies/top` | 500 (20) | 0.96 s | 520.7 | 3.81 ms | 191.34 ms | 85 (17.0%) | 415 (83.0%) |
| 3. Consulta a MariaDB (sin caché) | `GET /api/movies/top` | 300 (15) | 1.94 s | 154.5 | 96.92 ms | 224.85 ms | 258 (86.0%) | 42 (14.0%) |
| 4. Enviar reseñas (RabbitMQ) | `POST /api/movies/MOV-001/reviews` | 400 (20) | 1.61 s | 247.9 | 2.55 ms | 116.30 ms | 37 (9.2%) | 363 (90.8%) |

**Qué observamos en estas pruebas:**
- **El límite de peticiones de Traefik se activó:** como mandamos entre 154 y 646 peticiones por segundo y el límite estaba en `100 req/s` (con ráfagas de `200`), Traefik devolvió `HTTP 429` al excedente. Aunque eso bajó el porcentaje de respuestas exitosas en el script, evitó que las bases de datos se saturaran.
- **El tráfico sí se repartió entre ambas PCs:** al revisar el encabezado `X-Request-Trace`, vimos que las peticiones se iban alternando entre los pods de `web` y `api` que corrían en la PC 1 y la PC 2.
- **Redis bajó mucho el tiempo de respuesta:** consultar películas desde Redis dio una mediana (`p50`) de `3.81 ms`, contra `96.92 ms` cuando tuvo que ir directo a MariaDB.
- **RabbitMQ mantuvo rápida la API al guardar reseñas:** las peticiones `POST` contestaron con un `p50` de `2.55 ms` porque la API solo deja el mensaje en la cola `reviews.created` y el `worker` lo guarda después en MongoDB.

---

## 3. Pruebas de fallos (`scripts/k8s_chaos_monkey.py`)

Comando usado:
```bash
python3 ./scripts/k8s_chaos_monkey.py --host http://10.97.0.6 --concurrency 15 --attack-duration 8
```

- **Prueba base (sin tumbar pods, 15 hilos):** `351/351 OK (100%)` con `p95` de `195.3 ms`.
- **Total durante los fallos:** se enviaron `2,352` peticiones y `1,733` fueron exitosas (`73.68%` en total, tomando en cuenta que también hubo bloqueos `HTTP 429` por los picos de tráfico).

| Ronda | Qué se eliminó | Solicitudes | Disponibilidad (200) | p95 | Tiempo de recuperación | Resultado |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | 1 pod de `web` | 552 (`537` OK) | 97.3% | 1,834.6 ms | 68.7 s | Resistió |
| 2 | 1 pod de `api` | 1,013 (`775` OK) | 76.5% | 295.2 ms | 74.3 s | Degradado |
| 3 | 1 pod de `worker` | 279 (`264` OK) | 94.6% | 4,005.4 ms | 38.3 s | Degradado |
| 4 | 2 pods de `api` al mismo tiempo | 508 (`157` OK) | 30.9% | 65.2 ms | 24.9 s | Caída temporal |

Ronda 1:

![Captura 5](https://i.ibb.co/JTkXpFW/Screenshot-2026-11-26-174756.png)
![Captura 6](https://i.ibb.co/rfzxMzPj/Screenshot-2026-11-26-174821.png)

Ronda 2: 

![Captura 7](https://i.ibb.co/zVWnPWTg/Screenshot-2026-11-26-174841.png)
![Captura 8](https://i.ibb.co/DDKL408m/Screenshot-2026-11-26-174855.png)

Ronda 3:

![Captura 12](https://i.ibb.co/j9qqYgcx/Screenshot-2026-11-26-175045.png)
![Captura 13](https://i.ibb.co/20rPzkKc/Screenshot-2026-11-26-175055.png)

Ronda 4:

![Captura 14](https://i.ibb.co/Wjb5Y5S/Screenshot-2026-11-26-175104.png)
![Captura 11](https://i.ibb.co/N6xPmXc5/Screenshot-2026-11-26-175025.png)

Cuando borramos solo un pod de `web`, `api` o `worker` (rondas 1 a 3), el sistema siguió respondiendo porque las otras réplicas tomaron el tráfico. En la ronda 4, al eliminar las dos copias activas de la API juntas, sí hubo una caída temporal (`30.9%`), pero Kubernetes creó pods nuevos automáticamente y todo volvió a funcionar en **24.9 segundos** sin intervención manual.

También lo comprobamos desde el navegador: durante los picos apareció el aviso `Too Many Requests` (`429`) de Traefik y, al terminar el script, el portal siguió cargando normal ya atendido por los pods nuevos.

---

## 4. Uso de recursos y autoescalado

Justo al terminar las pruebas medimos el consumo con `kubectl top nodes` y `kubectl top pods`:

| Nodo | Computadora | CPU usado | CPU (%) | RAM usada | RAM (%) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `k3s-server` | PC 1 | `396m` | 19% | `1,564 MiB` | 53% |
| `k3s-agent-1` | PC 1 | `238m` | 11% | `647 MiB` | 34% |
| `k3s-agent-2` | PC 2 | `1,896m` | 94% | `1,420 MiB` | 48% |

**Comportamiento de los pods:**
- Con la carga, el autoescalado (HPA) subió automáticamente el número de copias:
  - `web`: de 2 a **3 pods** (`8m–19m` CPU / `3–4 MiB` RAM c/u)
  - `api`: de 2 a **3 pods** (`62m–120m` CPU / `47–131 MiB` RAM c/u)
  - `worker`: de 1 a **2 pods** (`7m–9m` CPU / `54–64 MiB` RAM c/u)
- Servicios de datos: `mariadb-0` (`4m` CPU / `68 MiB` RAM), `rabbitmq-0` (`109m` CPU / `140 MiB` RAM) y `redis-0` (`11m` CPU / `17 MiB` RAM).

---

## 5. Conclusiones

- El clúster repartido en las 2 laptops soportó todos los servicios al mismo tiempo manteniendo la RAM entre **34% y 53%** por nodo, aunque `k3s-agent-2` sí llegó al **94% de CPU** durante los picos por tener encima MongoDB, Grafana y el worker.
- El autoescalado funcionó durante las pruebas subiendo automáticamente los pods de `web`, `api` y `worker`.
- El sistema aguantó sin caerse cuando eliminamos un pod a la vez y se recuperó solo en **24.9 segundos** al tumbar toda la API, mientras el límite de peticiones de Traefik evitó que las bases de datos se saturaran.
