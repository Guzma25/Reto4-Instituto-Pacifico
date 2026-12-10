# Proyecto Final: Reto 4 - "¿Quién instaló eso?"
**Instituto Universitario del Pacífico** | *Técnicas de Seguridad Informática I (EID1067)*
**Equipo:** Taller 4

## 1. Introducción y Contexto
El presente repositorio documenta la implementación de un esquema de gobierno e identificación de activos para el Instituto Universitario del Pacífico. Ante la falta de visibilidad sobre el hardware y software de la organización, se desplegó una arquitectura de seguridad basada en el NIST CSF 2.0 (funciones Gobernar e Identificar), utilizando herramientas Open Source para inventariar, evaluar la postura de seguridad y detectar vulnerabilidades.

graph TD
    subgraph Laptop_Windows [Laptop Física Windows]
        WIN[WIN-SRV22<br>10.10.10.10]
        AgentW[GLPI Agent]
        AgentWZ[Wazuh Agent]
        WIN --- AgentW
        WIN --- AgentWZ
    end

    subgraph Laptop_Ubuntu [Laptop Física Ubuntu - VMware]
        subgraph VM_FortiGate [VM FortiGate]
            FG[FortiGate LAN<br>10.10.10.1]
        end
        subgraph VM_UBU [VM UBU-SOC 10.10.10.20]
            subgraph Docker [Docker Compose]
                WAZUH[Wazuh Manager]
                GLPI[GLPI Server]
            end
        end
    end

    AgentW -- "Puerto 8080 (Inventario)" --> GLPI
    AgentWZ -- "Puerto 1514 (Logs)" --> WAZUH
    WIN -- "Cable Ethernet" --- FG
    FG -- "Red LAN 10.10.10.0/24" --- VM_UBU

    classDef win fill:#0078D7,stroke:#fff,stroke-width:2px,color:#fff;
    classDef ubu fill:#E95420,stroke:#fff,stroke-width:2px,color:#fff;
    classDef fg fill:#EE3124,stroke:#fff,stroke-width:2px,color:#fff;
    classDef docker fill:#2496ED,stroke:#fff,stroke-width:2px,color:#fff;
    
    class WIN,AgentW,AgentWZ win;
    class VM_UBU,WAZUH,GLPI ubu;
    class FG fg;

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
```
Esto descargará las imágenes de Wazuh (Manager, Indexer y Dashboard) y las levantará en segundo plano. Una vez que termine, puedes verificar que los contenedores estén corriendo con el comando `docker ps`.

El Dashboard de Wazuh estará disponible en: `https://10.10.10.20` (usuario: `admin`, contraseña: `SecretPassword`)

### 3.2. GLPI
Para levantar el inventario, ve a la carpeta `docker/glpi/` y ejecuta:
```bash
docker compose up -d
```

Esto levantará GLPI y su base de datos MySQL. El panel de administración estará disponible en: http://10.10.10.20:8080 (usuario inicial: glpi, contraseña: glpi). Recuerda que para que los agentes envíen datos, debes habilitar la opción de inventario en Administration > Inventory.

---

## 4. Evaluación de Postura de Seguridad (SCA)

Se ejecutó el módulo **Security Configuration Assessment (SCA)** de Wazuh para medir la línea base y el impacto de los controles de hardening aplicados.

| Sistema Operativo | Score Inicial ("Antes") | Controles Aplicados | Score Final ("Después") |
| :--- | :--- | :--- | :--- |
| **Ubuntu 24.04 (UBU-SOC)** | 47% | 10 controles priorizados | **47%** (Score global se mantiene por la rigurosidad del benchmark, pero los 10 controles aplicados se validaron como "Passed" en el SCA). |
| **Windows Server 2022** | 23% | 10 controles priorizados | **38%** (Mejora de +15 puntos porcentuales). |

*(Nota: Las capturas de pantalla de estos escaneos se encuentran en la sección de Evidencias).*

## 5. Matriz de Criticidad de Activos

Se definió la criticidad de los activos basándose en el impacto al negocio (Confidencialidad, Integridad y Disponibilidad).

| ID | Activo | Tipo | Confidencialidad | Integridad | Disponibilidad | Criticidad Final |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A01** | **WIN-SRV22** | Servidor Físico | Alto | Alto | Alto | **CRÍTICO** |
| **A02** | **UBU-SOC** | Servidor Virtual | Medio | Alto | Alto | **CRÍTICO** |
| **A03** | **FortiGate VM** | Dispositivo de Red | Medio | Alto | Alto | **CRÍTICO** |
| **A04** | **GLPI (App)** | Software | Bajo | Medio | Medio | **MEDIO** |

**Justificación:** El servidor Ubuntu (UBU-SOC) es crítico porque aloja el SIEM (Wazuh) y el inventario (GLPI). Si un atacante lo compromete o lo tumba, el instituto pierde la visibilidad total de su red (Ceguera del SOC).

## 6. Evidencias de Funcionamiento

**1. Agentes registrados en Wazuh:**
![Agentes Wazuh]<img width="1157" height="629" alt="image" src="https://github.com/user-attachments/assets/3d9f3ef7-baa9-4c98-9024-ab92e560ebd0" />


**2. Inventario en GLPI (2 activos):**
![Inventario GLPI]<img width="1096" height="566" alt="image" src="https://github.com/user-attachments/assets/770dbbd8-ff70-4584-a7e8-563a2c091522" />


**3. Evaluación SCA de Windows (38%):**
![SCA Windows]<img width="1164" height="577" alt="image" src="https://github.com/user-attachments/assets/5dd2affd-2b8e-45fc-bc23-1af8776ed050" />

## 🐞 7. Informe de Vulnerabilidades
Como parte de la identificación de activos, se detectó software desactualizado en el WIN-SRV22.
![Vulnerabilidades](URL_DE_TU_IMAGEN_DE_VULNERABILIDADES)

## 👥 8. Autores
- [Einar Guzman]
- [Juan Meneses]
- [Keyse Gordon]
