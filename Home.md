# Documentación del Proyecto: Mini-IMDb (Sistema Distribuido de 3 Capas)


## Primera parte del proyecto: Prueba de Concepto (PoC)

En la etapa inicial se implementó y validó la arquitectura base utilizando contenedores Docker, balanceadores de carga HAProxy con alta disponibilidad (Keepalived VRRP), clústeres de bases de datos (MariaDB Galera, MongoDB Replica Set y Redis) y monitoreo centralizado con Nagios Core.

* [Informe de PoC del Sistema](https://github.com/dangwii/sistemadistribuido3capas/wiki/Informe-de-PoC-del-Sistema)

## Segunda parte del proyecto: Migración y Despliegue en Kubernetes (K3s)

En la segunda fase se evolucionó la infraestructura hacia un entorno orquestado con **K3s** distribuido en dos computadoras físicas (usando Multipass y Tailscale), incorporando procesamiento asíncrono con RabbitMQ, automatización CI/CD con GitHub Actions, GitOps con FluxCD, observabilidad con Grafana LGTM y seguridad con Wazuh.

* [Implementación de Plan de Migración](https://github.com/dangwii/sistemadistribuido3capas/wiki/Implementacion-de-Plan-de-Migracion)
* [Reporte de Pruebas de Desempeño en K3s](https://github.com/dangwii/sistemadistribuido3capas/wiki/Reporte-de-Pruebas-de-Desempe%C3%B1o-en-K3s)