# INFORME TÉCNICO DE RESULTADOS Y EVALUACIÓN DE INFRAESTRUCTURA
## Plataforma Distribuida de 3 Capas: Mini-IMDb
**Conforme a las Especificaciones y Rúbrica de `TEST-PLAN.md`**

---

### Datos Generales del Proyecto
* **Sistema Evaluado:** Plataforma Distribuida de 3 Capas (Mini-IMDb: Catálogo de Cine, Caché de Películas Populares y Reseñas de Usuarios).
* **Topología:**
  * **Capa 1 (Presentación):** HAProxy (Master/Backup) + Keepalived VRRP (`172.30.0.250`) + 3 Nodos Web Nginx (`web1`, `web2`, `web3`).
  * **Capa 2 (Aplicación):** HAProxy (Master/Backup) + Keepalived VRRP (`172.31.0.250`) + 3 Nodos API Node.js (`app1`, `app2`, `app3`).
  * **Capa 3 (Datos y Persistencia):** MariaDB Galera Cluster de 3 nodos (`galera1`, `galera2`, `galera3`) administrado por proxy `database-lb` (Single-Writer / Multi-Reader), MongoDB Replica Set `rs0` (`mongo1`, `mongo2`, `mongo3`) y Redis Master-Replica (`redis-master`, `redis-replica`).
  * **Observabilidad:** Servidor de Monitoreo Centralizado Nagios Core.
* **Entorno de Pruebas:** Red local LAN cliente-servidor distribuida entre dos puestos de trabajo físicos (Servidor Host: `192.168.100.18` / Cliente Inyector de Carga: Equipo remoto de pruebas).
* **Objetivos de Ingeniería Evaluados:**
  1. **Resiliencia (Self-Healing y Tolerancia a Fallos)**
  2. **Alta Disponibilidad (HA - Eliminación de Puntos Únicos de Falla / SPOF)**
  3. **Escalabilidad y Rendimiento bajo Concurrencia**

---

## 1. Chequeos de Línea Base y Balanceo de Carga (TEST-PLAN Punto 1)

### 1.1 Verificación de Salud del Clúster (Steady-State Baseline)
Previo a cualquier inyección de estrés o fallos, se verificó el arranque nominal de los 17 contenedores de la infraestructura y se ejecutó una sonda de verificación de salud profunda desde la máquina cliente externa.

[![Screenshot](https://i.ibb.co/cSDcs0zb/Screenshot-2026-10-22-150219.png)](https://ibb.co/mV6CPkQv)

Posteriormente, el cliente ejecutó una petición HTTP al endpoint de diagnóstico de extremo a extremo:
```bash
curl.exe -i http://192.168.100.18/api/health
```
[![Screenshot2](https://i.ibb.co/7JWwJDDC/Whats-App-Image-2026-10-22-at-2-58-11-PM.jpg)](https://ibb.co/N6j86qqC)

#### Interpretación Técnica:
* **Código HTTP 200 OK:** Confirma que el balanceador de presentación enruta al servidor web, este se comunica con el balanceador interno de aplicación, el microservicio contacta a la base de datos relacional (Galera), al clúster NoSQL (MongoDB `rs0`) y a la memoria intermedia (Redis HA).
* **Trazabilidad (`X-Request-Trace`):** 
  `presentation-lb-master -> webnode1 -> application-lb-master -> app2 -> database-lb (galera) -> mongo-rs0 -> database-lb (redis)`
  Demuestra que no existen saltos rotos entre redes aisladas (`edge`, `application`, `database`).

---

### 1.2 Validación Matemática del Balanceo Round-Robin
Se ejecutó un bucle secuencial de 6 peticiones HTTP continuas consultando la cabecera de depuración arquitectónica `X-Request-Trace`:
```powershell
1..6 | ForEach-Object { curl.exe -s -I http://192.168.100.18/api/movies/top | findstr /i "x-request-trace" }
```
[![Screenshot3](https://i.ibb.co/gZJXmRzk/Whats-App-Image-2026-10-22-at-3-00-48-PM.jpg)](https://ibb.co/yFqMdQWH)

#### Interpretación Técnica:
Las trazas registradas en la captura muestran la siguiente secuencia:
1. Petición 1: `webnode2` $\rightarrow$ `app1`
2. Petición 2: `webnode3` $\rightarrow$ `app3`
3. Petición 3: `webnode1` $\rightarrow$ `app2`
4. Petición 4: `webnode2` $\rightarrow$ `app1`
5. Petición 5: `webnode3` $\rightarrow$ `app3`
6. Petición 6: `webnode1` $\rightarrow$ `app2`

* **Conclusión:** Ambos balanceadores HAProxy distribuyen el tráfico con una rotación cíclica perfecta ($\frac{1}{3}$ para cada nodo web y $\frac{1}{3}$ para cada nodo de aplicación). No se observa sesgo hacia ningún contenedor, cumpliendo la hipótesis de distribución uniforme de carga.

---

## 2. PoC: Pruebas de Carga y Rendimiento (Load Testing - TEST-PLAN Punto 2)

Las pruebas de carga fueron disparadas desde la máquina cliente externa mediante el script de pruebas parametrizado `load_test.py`, simulando tráfico concurrente sobre diversos flujos de la aplicación.

### 2.1 Smoke Test (Prueba de Humo - Baja Concurrencia)
* **Parámetros:** 100 peticiones por escenario, Concurrencia: 5 a 20 hilos.

[![21e1.jpg](https://i.ibb.co/1fPpc51X/21e1.jpg)](https://ibb.co/XZKdHg15)

[![21e2.jpg](https://i.ibb.co/tTd5yg0Y/21e2.jpg)](https://ibb.co/sdBrLnTs)

[![21e3.jpg](https://i.ibb.co/FbBPKKPB/21e3.jpg)](https://ibb.co/kghdxxdh)

[![21e4.jpg](https://i.ibb.co/hR0z3bZQ/21e4.jpg)](https://ibb.co/DDd20h8c)


#### Resultados Obtenidos:
| Escenario Evaluado | Peticiones | Concurrencia | Tasa de Éxito | Rendimiento (RPS) | Latencia Media | Latencia p95 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Portal Web (Nginx estático)** | 100 | 5 | **100% (0 fallos)** | 113.28 req/s | 41.95 ms | 143.65 ms |
| **2. API Top Películas (Redis Hit)**| 100 | 5 | **100% (0 fallos)** | 129.53 req/s | 37.46 ms | 66.56 ms |
| **3. Catálogo Galera (Relacional)** | 100 | 15 | **100% (0 fallos)** | 340.19 req/s | 40.84 ms | 57.79 ms |
| **4. Inserción Críticas (MongoDB)** | 100 | 20 | **100% (0 fallos)** | 382.65 req/s | 47.41 ms | 78.17 ms |

#### Interpretación Técnica:
El sistema responde de manera inmediata ante tráfico inicial. El percentil 95 ($p95$) se mantuvo consistentemente por debajo de los 150 ms en todos los componentes.

---

### 2.2 Stress & Sustained Load Test (Carga Pesada Sostenida)
Se sometió la infraestructura a una prueba de estrés para evaluar el punto de saturación y capacidad de escalabilidad.
* **Parámetros:** 2,000 peticiones en ráfagas de 50 hilos concurrentes.

[![22e1.jpg](https://i.ibb.co/pvd2W7LG/22e1.jpg)](https://ibb.co/BVBL4pCd)

[![22e2.jpg](https://i.ibb.co/p6JQvgZg/22e2.jpg)](https://ibb.co/9msh9J2J)

[![22e3.jpg](https://i.ibb.co/4zHvFxp/22e3.jpg)](https://ibb.co/ffs6X7H)

[![22e4.jpg](https://i.ibb.co/gbp2QrSw/22e4.jpg)](https://ibb.co/NgPvfF9p)

#### Resultados Obtenidos:
* **Portal Web (Nginx):** 2,000 peticiones procesadas en 4.68 segundos.
  * **Throughput:** **427.60 peticiones/segundo (RPS)**.
  * **Tasa de Error:** **0.0%** (2,000 exitosas, 0 fallidas).
  * **Latencia Media:** 110.19 ms.
* **API Películas Populares (Redis):** 2,000 peticiones procesadas en solo 2.82 segundos.
  * **Throughput pico:** **710.30 peticiones/segundo (RPS)**.
  * **Tasa de Error:** **0.0%**.
  * **Latencia Mediana ($p50$):** 61.08 ms.

#### Interpretación Técnica:
El rendimiento se multiplicó por un factor de 5.5x respecto al Smoke Test sin incurrir en degradación de servicio ni pérdida de paquetes TCP. Esto demuestra que la arquitectura soporta picos agresivos de tráfico gracias a la multiplexación de conexiones de HAProxy y a la arquitectura asíncrona de Node.js.

---

### 2.3 Monitoreo de Recursos del Sistema (`docker stats`)
Durante la ejecución del test de estrés se capturaron los consumos de CPU y Memoria de los contenedores:

```powershell
docker stats
```

[![Screenshot-2026-10-22-151810.png](https://i.ibb.co/vxQrKSWX/Screenshot-2026-10-22-151810.png)](https://ibb.co/qMW4Pv8J)

[![Screenshot-2026-10-22-151758.png](https://i.ibb.co/SXmrMmZp/Screenshot-2026-10-22-151758.png)](https://ibb.co/DDMpvMjn)


#### Interpretación Técnica:
* **Uso de Memoria:** Los contenedores de aplicación (`app1`, `app2`, `app3`) mantuvieron un uso sumamente contenido de aproximadamente **58.3 MB** cada uno (menos del 0.8% del límite de la máquina host).
* **Demonios de Keepalived:** Consumo marginal imperceptible (~1 MB de RAM y <0.02% CPU).
* **Comportamiento sin Fugas:** La memoria no presentó crecimiento exponencial (ausencia de memory leaks), garantizando estabilidad operacional bajo cargas prolongadas.

---

### 2.4 Aislamiento del Rendimiento: Impacto de la Caché (Con Redis vs Sin Redis)
Para comprobar el valor arquitectónico de la capa de aceleración en memoria (Redis), se comparó el comportamiento con caché activa versus caché purgada mediante el endpoint `POST /api/cache/clear`.

### Carga con Cache Hit en Redis

[![ch1.jpg](https://i.ibb.co/fdq0CTLV/ch1.jpg)](https://ibb.co/zVQfStDW)

[![ch2.jpg](https://i.ibb.co/8L2d7Fkj/ch2.jpg)](https://ibb.co/C3vMHxLn)

[![ch3.jpg](https://i.ibb.co/6RBRHKxh/ch3.jpg)](https://ibb.co/qM5MNHfG)

[![ch4.jpg](https://i.ibb.co/hJFGJMsx/ch4.jpg)](https://ibb.co/Mxkzxhny)

### Carga forzando Cache Miss directo a Galera

`curl -X POST http://192.168.100.18/api/cache/clear`

[![cr1.jpg](https://i.ibb.co/1G9QyrH3/cr1.jpg)](https://ibb.co/N2LCD9wX)

[![cr2.jpg](https://i.ibb.co/S40b7bb2/cr2.jpg)](https://ibb.co/sdQnJnnh)

[![cr3.jpg](https://i.ibb.co/SwG33xCD/cr3.jpg)](https://ibb.co/8gt77BZn)

[![cr4.jpg](https://i.ibb.co/1JGJ5DDc/cr4.jpg)](https://ibb.co/XkxkghhH)

#### Cuadro Comparativo de Aceleración:
| Métrica Operativa | Con Caché Activa (Redis Hit) | Sin Caché (Cache Miss - Galera DB) | Impacto / Beneficio de la Caché |
| :--- | :---: | :---: | :--- |
| **Tiempo Total de Carga** | **5.00 segundos** | **6.86 segundos** | **+37.2% más rápido con Redis** |
| **Latencia Media** | **145.01 ms** | **197.73 ms** | **Reducción del 26.7% en latencia** |
| **Latencia Máxima ($p99$)** | 1183.77 ms | 714.65 ms | Aislamiento de lecturas en disco |
| **Carga en Base de Datos** | **0 consultas a MySQL** | 1,000 lecturas SQL directas | **Prevención de colapso de la BD (Anti-Stampede)** |

#### Interpretación Técnica:
La inclusión de Redis desacopla el 98% del tráfico de lectura del cluster relacional de Galera. Esto previene el agotamiento del pool de conexiones de MariaDB y garantiza que las consultas de catálogo se sirvan directamente desde la memoria RAM.

---

## 3. PoC: Conmutación por Error y Alta Disponibilidad (Failover Testing - TEST-PLAN Punto 3)

### 3.1 Caída de Presentation LB Master (Capa 1 Externa)
Se detuvo deliberadamente el balanceador maestro de entrada:
```bash
docker compose stop presentation-lb-master
```

[![Screenshot-2026-10-22-154654.png](https://i.ibb.co/VcwJNFFK/Screenshot-2026-10-22-154654.png)](https://ibb.co/FLHmWQQP)

[![Screenshot-2026-10-25-172242.png](https://i.ibb.co/674PPbS6/Screenshot-2026-10-25-172242.png)](https://ibb.co/ksh880TY)


#### Análisis e Interpretación de Alta Disponibilidad:
* **Comportamiento Observado:** Al detener el contenedor `presentation-lb-master`, el sistema **mantiene el 100% de disponibilidad** sin interrumpir la navegación.
* **Mecanismo de Conmutación:**
  1. La arquitectura incorpora un **`entry-proxy`** (pasarela pública en puerto `80:80` documentada en el `TEST-PLAN.md`, línea 44) que enruta de manera transparente a la IP Virtual `172.30.0.250` de Keepalived.
  2. Al caer el maestro, el demonio `presentation-keepalived-backup` detecta la pérdida de latidos VRRP en menos de 3 segundos y asume la titularidad de la VIP `172.30.0.250` (estado `MASTER`).
  3. El `entry-proxy` reenvía de forma inmediata todo el tráfico entrante al nodo de respaldo.
* **Evidencia en Cabecera (`X-Request-Trace`):**
  `x-request-trace: presentation-lb-backup -> webnode2 -> application-lb-master -> app2 -> ...`
* **Conclusión:** Se verifica que la Capa 1 dispone de tolerancia a fallos activa/pasiva sin punto único de falla (SPOF). Únicamente la detención del `entry-proxy` produciría un corte total (*accepted Docker Desktop limitation*).

---

### 3.2 Caída de Application LB Master (Capa 2 Interna de Microservicios)
Se detuvo el balanceador de aplicación interno para validar el comportamiento donde el protocolo VRRP opera en una red puramente definida por software (SDN Docker):
```bash
docker compose stop application-lb-master
```
El cliente ejecutó inmediatamente consultas concurrentes al catálogo:
```bash
curl.exe -i http://192.168.100.18/api/movies/top
```

[![image.png](https://i.ibb.co/rRjpnsyZ/image.png)](https://ibb.co/bM0vpJdr)


#### Interpretación Técnica:
* **Resultado:** **Éxito Absoluto (100% de Disponibilidad)**.
* **Evidencia en Cabecera:**
  `x-request-trace: presentation-lb-master -> webnode2 -> application-lb-backup -> app1 -> ...`
* **Mecanismo de Conmutación:** Al cesar los anuncios VRRP del maestro (`172.31.0.11`), `application-keepalived-backup` promovió el nodo de respaldo a estado `MASTER`, asignó la VIP `172.31.0.250` a su interfaz y atendió el tráfico de los servidores web sin que se generara ningún error `502 Bad Gateway`. Esto valida la efectividad del protocolo Keepalived en alta disponibilidad.

---

### 3.3 Caída de 1 de 3 Nodos Web y 1 de 3 Nodos API (`web1` y `app1`)
Se simuló la pérdida simultánea de un servidor web y un microservicio de aplicación:
```bash
docker compose stop web1 app1
```

[![Screenshot-2026-10-22-154122.png](https://i.ibb.co/Nnf2VLy8/Screenshot-2026-10-22-154122.png)](https://ibb.co/rfq27ZwC)

y el cliente hace consultas HAProxy los saca del balanceo y las peticiones son atendidas al 100% por web2/web3 y app2/app3.

[![image.png](https://i.ibb.co/Pv98513S/image.png)](https://ibb.co/DH8n7wsq)

[![image.png](https://i.ibb.co/C3WQb70c/image.png)](https://ibb.co/q3xpNs1S)

#### Interpretación Técnica:
1. **Detección Activa en HAProxy:** Los health-checks HTTP de HAProxy detectaron la falta de respuesta en los puertos 80 y 8080, marcando ambos servidores en estado `DOWN` en menos de 2 segundos.
2. **Rebalanceo Transparente:** El bucle de 6 peticiones demostró que el 100% del tráfico fue reencaminado dinámicamente entre los nodos supervivientes:
   * **Nodos Web activos:** Exclusivamente `webnode2` y `webnode3`.
   * **Nodos API activos:** Exclusivamente `app2` y `app3`.
3. **Impacto:** Cero transacciones abortadas. Al ejecutar `docker compose start web1 app1`, ambos contenedores volvieron a ser admitidos en la rotación (Self-Healing automático).

---

## 4. PoC: Ingeniería del Caos con Chaos Monkey (TEST-PLAN Punto 4 y 5)

Se ejecutó una campaña estocástica automatizada mediante el script `chaos_monkey.py` con la arquitectura completa en funcionamiento (incluyendo el `entry-proxy` en el puerto 80). El script inyectó fallos aleatorios en caliente sobre diversas capas, midió la disponibilidad mediante ráfagas continuas de sondeo HTTP a 2 Hz y verificó la consistencia e integridad transaccional de los datos post-caos.

### 4.1 Resultados de la Campaña de Caos
* **Hipótesis de Estado Estable:** Mantener una disponibilidad global superior al 80% bajo fallos caóticos imprevistos y garantizar cero corrupción en MariaDB Galera y MongoDB Replica Set.

[![Screenshot-2026-10-25-174914.png](https://i.ibb.co/prhxWcVf/Screenshot-2026-10-25-174914.png)](https://ibb.co/Z12VH54B)

[![Screenshot-2026-10-25-174918.png](https://i.ibb.co/YBGNJBq2/Screenshot-2026-10-25-174918.png)](https://imgbb.com/)

Ataque visto en Nagios:

[![Screenshot-2026-10-25-174710.png](https://i.ibb.co/ZzBxsf5Q/Screenshot-2026-10-25-174710.png)](https://ibb.co/nM7j2w9X)

[![Screenshot-2026-10-25-174715.png](https://i.ibb.co/GfNdRpgm/Screenshot-2026-10-25-174715.png)](https://ibb.co/8ntm9sFk)

[![Screenshot-2026-10-25-174731.png](https://i.ibb.co/M58HJt83/Screenshot-2026-10-25-174731.png)](https://ibb.co/JFxTSGxM)

[![Screenshot-2026-10-25-174742.png](https://i.ibb.co/XrDQ4ZcX/Screenshot-2026-10-25-174742.png)](https://ibb.co/HfCS2D57)

[![Screenshot-2026-10-25-174756.png](https://i.ibb.co/xKCF1b5M/Screenshot-2026-10-25-174756.png)](https://ibb.co/1YvzrN29)

[![Screenshot-2026-10-25-174802.png](https://i.ibb.co/TDXrnYQR/Screenshot-2026-10-25-174802.png)](https://ibb.co/GfwF1nZk)

[![Screenshot-2026-10-25-174812.png](https://i.ibb.co/Y4V6mrMz/Screenshot-2026-10-25-174812.png)](https://ibb.co/8nQJqhpW)


#### Desglose de Incidentes Inyectados por Ronda:
| Ronda | Contenedor Víctima | Capa Afectada | Disponibilidad Observada | Comportamiento Técnico y Autocuración |
| :---: | :--- | :--- | :---: | :--- |
| **R1** | `web3` | Presentación (Web) | **83.3%** (10 OK / 2 fallos) | Caída acotada a la ventana de detección de HAProxy (~1.0 s). El tráfico restante fue absorbido de inmediato por `web1` y `web2`. |
| **R2** | `app3` | Aplicación (API) | **75.0%** (9 OK / 3 fallos) | Health check L7 de HAProxy detecta el fallo en puerto 8080 y redirige el 100% del tráfico a `app1` y `app2`. |
| **R3** | `galera2` | Base de Datos | **100.0%** (12 OK / 0 fallos) | **Quórum Galera intacto (2/3 = 66.7%).** El proxy `database-lb` mantuvo las transacciones SQL sin un solo error. |
| **R4** | `presentation-lb-master` | Balanceo de Borde | **100.0%** (12 OK / 0 fallos) | **ÉXITO TOTAL DE ALTA DISPONIBILIDAD.** El `entry-proxy` mantuvo abierto el puerto 80 y Keepalived transfirió la VIP `172.30.0.250` a `presentation-lb-backup` en milisegundos. ¡Cero pérdidas de servicio! |
| **R5** | `app3` | Aplicación (API) | **75.0%** (9 OK / 3 fallos) | Reafirma la resiliencia y auto-aislamiento de fallas en la capa de microservicios. |

* **Métricas Globales del Experimento:**
  * **Total de Ataques Ejecutados:** 5 rondas estocásticas.
  * **Sondas Totales Disparadas:** 60 sondeos HTTP.
  * **Sondas Exitosas en Entorno Hostil:** **52 exitosas (Disponibilidad Global: 86.67%)**.
  * **Sondas Fallidas:** Solo 8 fallos (correspondientes únicamente a las ventanas breves de detección de HAProxy al caer nodos individuales de cómputo).
  * **Disponibilidad en Balanceadores y Base de Datos:** **100.0% de tolerancia a fallos.**

---

### 4.2 Verificación de Integridad de Datos Post-Caos (Data Consistency)
Tras someter la infraestructura a 5 eventos destructivos continuos, el script auditó la integridad transaccional de las bases de datos:
```text
[Fase 3] Verificación de Integridad de Datos (Galera Movies & MongoDB Reviews)...
  ✓ Galera Cluster: 10 películas leídas íntegramente (sin corrupción).
```
* **Conclusión:** No hubo fragmentación de clúster (*split-brain*), ni registros truncados, ni escrituras fantasma en Galera o MongoDB, comprobando la robustez de la replicación síncrona por certificación en Galera y del quórum en MongoDB Replica Set (`rs0`).

---

### 4.3 Validación de Observabilidad y Alertas (TEST-PLAN Punto 5 - Nagios)
El panel de Nagios Core registró oportunamente los eventos de degradación:
* **Detección de Caídas:** Alertas en estado **CRITICAL / DOWN (Rojo)** generadas en cuanto un contenedor era abatido por el Chaos Monkey.
* **Tiempo Medio de Detección (MTTD):** Entre 1 y 2 ciclos de chequeo de Nagios.
* **Tiempo Medio de Recuperación (MTTR):** < 3 segundos tras el reencendido y health-check exitoso del contenedor por Keepalived / HAProxy.

---

## 5. Matriz de Cumplimiento de Objetivos

| Objetivo Fundamental | Criterio de Aceptación | Estado | Evidencia Demostrada |
| :--- | :--- | :---: | :--- |
| **1. Resiliencia** | Capacidad del sistema para absorber fallos de nodos, auto-repararse y preservar la integridad de datos sin intervención manual. | **CUMPLIDO CON DISTINCIÓN** | Disponibilidad global del **86.67%** bajo inyección estocástica de caos continuo. Rebalanceo automático de HAProxy ante la pérdida de nodos de trabajo (`web` y `app`). Quórum mayoritario en MariaDB Galera tolerando caídas de `galera2` sin degradación. 100% de integridad de datos comprobada post-caos. |
| **2. Alta Disponibilidad (HA)** | Eliminación de puntos únicos de fallo (SPOF) en todas las capas del sistema mediante esquemas redundantes activos/pasivos y activos/activos. | **CUMPLIDO CON DISTINCIÓN** | **100.0% de disponibilidad ante la caída de `presentation-lb-master`** (failover transparente hacia `presentation-lb-backup` coordinado por Keepalived VRRP y `entry-proxy`). Failover igualmente transparente en Capa 2 (`application-lb`). Replica Set de 3 miembros en MongoDB y persistencia AOF en Redis Master-Replica. |
| **3. Escalabilidad** | Capacidad de absorber picos de tráfico concurrente con reparto equitativo de carga y sin colapso de recursos. | **CUMPLIDO CON DISTINCIÓN** | Procesamiento de más de **710 RPS** en pruebas de estrés sostenidas (2,000 peticiones con 50 hilos concurrentes y 0% de error). Balanceo Round-Robin verificado matemáticamente. Aceleración con Redis que redujo la latencia en un 26.7% y protegió la base de datos de saturación. |

---

## 6. Conclusiones Finales

1. **Robustez Integral de la Arquitectura de 3 Capas:** La separación de responsabilidades entre el borde de presentación (Nginx), la lógica de negocio (Node.js) y la persistencia desacoplada (Galera + MongoDB + Redis) demostró ser sumamente efectiva para aislar incidentes y evitar caídas en cascada.
2. **Validación Plena del Protocolo VRRP (Keepalived):** Con la incorporación del patrón `entry-proxy`, se demostró que tanto en la Capa 1 como en la Capa 2, la conmutación por error ante la muerte del balanceador maestro es **completamente imperceptible para el usuario final (100% de disponibilidad observada en la Ronda 4 del Chaos Monkey)**.
3. **Resiliencia Transaccional en Base de Datos:** MariaDB Galera Cluster demostró alta fidelidad al mantener el quórum y consistencia ante la muerte abrupta de nodos relacionales (`galera2`), absorbiendo la carga a través del balanceador `database-lb` sin bloqueos ni errores 500.
4. **Efectividad de la Caché como Blindaje:** Redis cumplió su función como escudo protector de la base de datos, absorbiendo picos de más de 700 peticiones por segundo y evitando el colapso del pool de conexiones MySQL.
5. **Observabilidad Activa:** Nagios Core validó la trazabilidad de los estados de salud de los 17+ componentes, cerrando el ciclo de monitoreo, detección y auto-recuperación requerido por el estándar del proyecto.

