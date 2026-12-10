# Política de Uso Aceptable y Software Autorizado
**Instituto Universitario del Pacífico**

## 1. Propósito
Establecer las normas para el uso seguro de los recursos tecnológicos (servidores, equipos de escritorio y red) del Instituto Universitario del Pacífico, garantizando la confidencialidad, integridad y disponibilidad de la información académica y administrativa.

## 2. Alcance
Aplica a todos los empleados, docentes y personal de TI que utilicen los equipos del laboratorio, así como a los administradores del SOC (`UBU-SOC` y `WIN-SRV22`).

## 3. Reglas de Uso Aceptable
- **Confidencialidad:** Los usuarios no deben compartir credenciales de acceso. El acceso a los expedientes de los alumnos está restringido al personal autorizado.
- **Uso del equipo:** Los servidores `WIN-SRV22` y `UBU-SOC` son de uso exclusivo para las funciones institucionales. Prohibido instalar software de entretenimiento (juegos, reproductores no autorizados).
- **Correo y navegación:** Queda prohibido el uso de los recursos de red para fines ilícitos, descarga de contenido malicioso o minería de criptomonedas.

## 4. Lista Blanca de Software Autorizado
Para prevenir la instalación de software vulnerable o no autorizado (como el detectado en el incidente simulado), solo se permite el siguiente software base:

| Software | Versión Permitida | Uso |
| :--- | :--- | :--- |
| Windows Server | 2022 Standard | Sistema Operativo Servidor |
| Ubuntu Server | 24.04 LTS | Sistema Operativo SOC |
| Wazuh Agent | 4.14.10 | Monitoreo y SCA |
| GLPI Agent | 1.21 | Inventario de activos |
| Navegadores Web | Actualizados | Gestión del Dashboard |

**Nota:** Cualquier software fuera de esta lista debe ser aprobado por el área de TI y registrado en GLPI antes de su instalación.

## 5. Monitoreo y Consecuencias
El cumplimiento de esta política es monitoreado por el SOC a través de **Wazuh (SCA)**. El incumplimiento (instalación de software no autorizado) generará alertas en el SIEM y será escalado al área de auditoría institucional.
