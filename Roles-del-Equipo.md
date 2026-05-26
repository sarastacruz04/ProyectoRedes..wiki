# Roles del Equipo

> **Proyecto:** Diseño e Implementación de una Red Empresarial — SurConnect IT Solutions  
> **Asignatura:** Redes y Comunicación de Datos — 2026-1

---

## Distribución de Roles

| Integrante | Rol | Secciones |
|------------|-----|-----------|
| Maikol Smit Gutiérrez Bello | Infraestructura y Virtualización | 5.2 |
| Sara Santacruz Corredor | Active Directory y Políticas de Grupo | 5.4 |
| Diego Gomez Papagayo | Control de Acceso Perimetral y Proxy | 5.3 |
| Camilo Andrés Gutiérrez Barriga | Servidor Web, Servidor de Archivos y DNS | 5.5 + 5.6 |

---

## Maikol Smit Gutiérrez Bello — Infraestructura y Virtualización (5.2)

**Rol:** Núcleo del proyecto. Responsable de levantar y mantener todo el entorno virtualizado sobre el que opera el resto del equipo.

### Actividades y contribuciones

- Selección y justificación del hipervisor (VirtualBox) para el entorno de laboratorio.
- Creación y configuración de las 4 redes virtuales internas que aíslan cada zona de seguridad:
  - Red LAN (`172.16.0.0/18`)
  - Red Servidores Internos (`172.16.64.0/24`)
  - Red DMZ (`172.16.128.0/24`)
  - Red WAN (simulada hacia Internet)
- Instalación y configuración inicial de **FW-PFSENSE** con sus 4 interfaces de red.
- Despliegue de todas las máquinas virtuales del proyecto:

| VM | SO | Zona |
|----|-----|------|
| FW-PFSENSE | pfSense | Todas las zonas |
| SRV-AD | Windows Server 2022 | Servidores Internos |
| SRV-FILES | Windows Server 2022 | Servidores Internos |
| SRV-DHCP | Ubuntu Server 22.04 | Servidores Internos |
| SRV-WEB | Ubuntu Server 22.04 | DMZ |
| PC-WIN-01 | Windows 11 Pro | LAN |
| PC-WIN-02 | Windows 11 Pro | LAN |
| PC-LNX-01 | Ubuntu Desktop 22.04 | LAN |

- Verificación de conectividad entre zonas (ping entre VMs pasando por pfSense).
- Coordinación con el resto del equipo para dar acceso a las VMs en el momento en que cada uno debía ejecutar su configuración.

---

## Sara Santacruz Corredor — Active Directory y Políticas de Grupo (5.4)

**Rol:** Responsable de la autenticación centralizada y las políticas de acceso por rol (R5).

### Actividades y contribuciones

- Investigación y documentación del proceso de instalación de **AD DS** en Windows Server 2022.
- Diseño de la estructura de Unidades Organizativas:
  - `OU=Empleados` — usuarios normales con GPOs restrictivas
  - `OU=SoporteTI` — analistas con permisos elevados
  - `OU=EquiposLAN` — equipos del dominio
  - `OU=Grupos` — grupos de seguridad
- Creación de los grupos de seguridad `GRP-EmpleadosGenerales` y `GRP-SoporteTI`.
- Creación de usuarios de prueba (`juan.garcia`, `soporte.tecnico01`) y asignación a sus grupos.
- Unión de PC-WIN-01, PC-WIN-02 y PC-LNX-01 al dominio `sdmc.net`.
- Implementación y validación de las 7 políticas GPO del requerimiento R5:

| GPO | Política | Vinculada a |
|-----|----------|-------------|
| `GPO-PoliticasContrasenas` | Longitud mínima 10 chars, complejidad, bloqueo tras 3 intentos | Dominio raíz |
| `GPO-RestriccionesEmpleados` | Deshabilitar Panel de Control y CMD | `OU=Empleados` |
| `GPO-RestriccionesSoftware` | Restringir instalación de software | `OU=SURCONNECT` |
| `GPO-SeguridadEquipos` | Deshabilitar cuenta de invitado | `OU=EquiposLAN` |

- Configuración de la **Delegación de Control** para que únicamente `GRP-SoporteTI` pueda desbloquear cuentas.
- Documentación completa del proceso, comandos PowerShell y evidencias de validación.

---

## Diego Gomez Papagayo — Control de Acceso Perimetral y Proxy (5.3)

**Rol:** Responsable de la seguridad perimetral: reglas de firewall entre zonas y filtrado de contenido web (R2, R3).

### Actividades y contribuciones

- Investigación y documentación de las reglas de firewall necesarias por zona en pfSense.
- Diseño de la tabla de reglas inter-zona aplicando el principio de mínimo privilegio:
  - LAN → Servidores Internos: solo puertos necesarios (AD, DNS, SMB, RDP)
  - LAN → DMZ: solo HTTPS (443) hacia SRV-WEB
  - LAN → WAN: tráfico web filtrado por Squid
  - DMZ → LAN/Servidores Internos: denegado por defecto
- Restricción de administración remota de servidores: solo SSH (puerto 22) para Linux y RDP (puerto 3389) para Windows. Bloqueo explícito de TeamViewer, AnyDesk y similares.
- Instalación y configuración de **Squid + SquidGuard** en pfSense como paquetes integrados para filtrado de contenido web por categorías (bloqueo de contenido adulto y no autorizado).
- Configuración de los puertos de Active Directory en la interfaz OPT1 (Servidores Internos) para que los clientes LAN puedan autenticarse contra SRV-AD.
- Apertura controlada de puertos hacia la DMZ para acceso al portal corporativo.
- Documentación de todas las reglas aplicadas con capturas de la WebGUI de pfSense.

---

## Camilo Andrés Gutiérrez Barriga — Servidor Web, Servidor de Archivos y DNS (5.5 + 5.6)

**Rol:** Responsable del portal corporativo en la DMZ, el repositorio de software para SoporteTI y la resolución DNS interna (R6, R7).

### Actividades y contribuciones

**Servidor Web — SRV-WEB (DMZ):**
- Diseño del portal corporativo de SurConnect IT Solutions (HTML/CSS).
- Instalación y configuración de **Apache/Nginx** en Ubuntu Server 22.04.
- Configuración de HTTPS con certificado autofirmado.
- El sitio es accesible desde la LAN mediante el dominio definido por el equipo.

**Servidor de Archivos — SRV-FILES (Servidores Internos):**
- Configuración del recurso compartido **SMB** en Windows Server 2022.
- Restricción de acceso al repositorio de software exclusivamente al grupo `GRP-SoporteTI`, integrado con la autenticación de Active Directory.
- Carga de al menos un instalador de software de prueba para demostración en sustentación.

**DNS interno:**
- Configuración del servidor DNS en SRV-AD para resolución interna del dominio `sdmc.net`.
- Creación del registro DNS que apunta el nombre del portal corporativo a la IP de SRV-WEB en la DMZ.
- Verificación de resolución de nombres desde los equipos de la LAN.

---

## Coordinación del equipo

La estrategia de trabajo fue la siguiente: mientras Maikol levantaba la infraestructura virtualizada, los demás integrantes prepararon en paralelo la documentación, los comandos y las configuraciones de su área. Una vez que Maikol entregó acceso a cada VM, cada integrante ejecutó su parte directamente sobre el entorno real y validó el funcionamiento.

| Fase | Actividad | Responsable |
|------|-----------|-------------|
| 1 | Diseño de arquitectura y direccionamiento IP | Todo el equipo |
| 2 | Montaje del entorno virtualizado y pfSense base | Maikol |
| 3 | Reglas de firewall y proxy Squid | Diego |
| 3 | Active Directory, GPOs y delegación | Sara |
| 3 | Servidor web, SMB y DNS | Camilo |
| 4 | Validación integrada y pruebas finales | Todo el equipo |
| 5 | Documentación wiki y video | Todo el equipo |

---

> **Asignatura:** Redes y Comunicación de Datos — 2026-1  
> **Empresa:** SurConnect IT Solutions