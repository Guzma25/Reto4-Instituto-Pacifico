# Proyecto Final: Reto 4 - "¿Quién instaló eso?"
**Instituto Universitario del Pacífico** | *Técnicas de Seguridad Informática I (EID1067)*
**Equipo:** Taller 4

## 1. Introducción y Contexto
El presente repositorio documenta la implementación de un esquema de gobierno e identificación de activos para el Instituto Universitario del Pacífico. Ante la falta de visibilidad sobre el hardware y software de la organización, se desplegó una arquitectura de seguridad basada en el NIST CSF 2.0 (funciones Gobernar e Identificar), utilizando herramientas Open Source para inventariar, evaluar la postura de seguridad y detectar vulnerabilidades.

## 2. Arquitectura del Laboratorio
El núcleo del laboratorio se desplegó en un servidor **Ubuntu 24.04 (UBU-SOC)**, el cual actúa como el cerebro del SOC y del inventario. La arquitectura lógica es la siguiente:

- **Perímetro:** FortiGate VM (Firewall, NAT y Syslog).
- **Servidor SOC (10.10.10.20):** Ubuntu 24.04 con Docker.
  - **Wazuh (SIEM):** Desplegado en contenedores (Manager, Indexer, Dashboard) para el monitoreo de eventos y evaluación de configuración (SCA).
  - **GLPI:** Desplegado en Docker (junto a MySQL) en el puerto `8080` para el inventario de activos.
- **Red:** Segmento LAN `10.10.10.0/24` con salida a Internet a través de la política NAT del FortiGate.

## 3. Despliegue de los Servicios (Docker)

### 3.1. Wazuh
Para levantar el SIEM, ve a la carpeta `docker/wazuh/` y ejecuta:
```bash
docker compose up -d
