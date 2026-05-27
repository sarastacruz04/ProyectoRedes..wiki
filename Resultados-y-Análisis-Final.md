# Resultados y Análisis Final
 
Responsable: Sara Santacruz Corredor  
Asignatura: Redes y Comunicación de Datos — 2026-1  
Empresa: SurConnect IT Solutions  
Dominio: sdmc.net
 
---
 
## Tabla de Contenido
 
1. Resumen Ejecutivo
2. Cumplimiento de Requerimientos
3. Resultados por Componente
4. Incidente Técnico — SRV-FILES (R6)
5. Métricas de la Implementación
6. Lecciones Aprendidas
7. Conclusión del Análisis
---
 
## 1. Resumen Ejecutivo
 
El proyecto de diseño e implementación de la red empresarial de SurConnect IT Solutions logró implementar y validar de forma exitosa la arquitectura de segmentación por zonas, la autenticación centralizada, el filtrado de contenido web, el control de acceso perimetral y el portal corporativo. De los seis requerimientos técnicos principales (R2, R3, R5, R6, R7 y la infraestructura base), cinco quedaron completamente operativos y validados en el entorno de laboratorio. El requerimiento R6 (servidor de archivos SMB) quedó documentado y configurado a nivel de comandos, pero no pudo validarse en producción debido a un fallo de acceso a la máquina virtual SRV-FILES durante la fase final de pruebas.
 
---
 
## 2. Cumplimiento de Requerimientos
 
| Requerimiento | Descripción | Estado | Evidencia |
|---|---|---|---|
| Infraestructura base | Redes virtuales, VMs, pfSense con 4 interfaces | ✅ Completado | E-M01 a E-M08 |
| R2 — Control de administración remota | Solo SSH (22) y RDP (3389); bloqueo de TeamViewer, AnyDesk, VNC | ✅ Completado | Reglas pfSense OPT1/OPT2 |
| R3 — Filtrado de contenido web | Squid + SquidGuard en pfSense, bloqueo por categorías | ✅ Completado | Configuración Squid activa |
| R5 — Autenticación centralizada y GPOs | AD DS en SRV-AD, 4 GPOs, delegación SoporteTI | ✅ Completado | E-01 a E-12 |
| R6 — Repositorio SMB | Share SMB restringido a GRP-SoporteTI en SRV-FILES | ⚠️ Parcial | Documentado, sin validación en producción |
| R7 — Servidor web corporativo en DMZ | Nginx + HTTPS en SRV-WEB, NAT desde WAN, DNS interno | ✅ Completado | E-W01 a E-W04 |
 
**Tasa de cumplimiento: 5/6 requerimientos validados en producción (83%)**
 
---
 
## 3. Resultados por Componente
 
### 3.1 Infraestructura — Maikol
 
Se levantó el entorno completo en VMware Workstation Pro con cuatro redes virtuales aisladas (VMnet1 LAN, VMnet2 Servidores Internos, VMnet3 DMZ, VMnet0 WAN). FW-PFSENSE quedó operativo con sus cuatro interfaces configuradas y verificadas. La conectividad entre zonas fue validada mediante ping y tracert, confirmando que todo el tráfico inter-zona pasa exclusivamente por pfSense como único punto de control.
 
### 3.2 Control de acceso perimetral — Diego (R2 y R3)
 
Las reglas de firewall entre zonas quedaron implementadas bajo el principio de mínimo privilegio. Se verificó el bloqueo de TeamViewer (TCP 5938), AnyDesk (TCP 443/6568) y VNC (TCP 5900) hacia la zona de Servidores Internos y DMZ. El acceso administrativo quedó restringido exclusivamente a SSH para servidores Linux y RDP para servidores Windows.
 
El filtrado de contenido web mediante Squid + SquidGuard instalado directamente en pfSense quedó operativo. Las categorías bloqueadas (adultos, violencia, juegos de azar, odio) fueron configuradas usando la blacklist de Shallalist. Se optó por filtrado por SNI en lugar de SSL Inspection para evitar la instalación de certificados CA en los equipos cliente.
 
Un reto técnico resuelto fue el conflicto de orden en reglas de firewall, donde reglas más generales tenían prioridad sobre reglas específicas. Se resolvió reorganizando manualmente el orden de reglas y usando la herramienta Diagnostics → Test Rule de pfSense para verificar la coincidencia correcta.
 
### 3.3 Active Directory y GPOs — Sara (R5)
 
El controlador de dominio SRV-AD quedó operativo en 172.16.64.2 con el dominio sdmc.net. Se implementaron las cuatro GPOs del requerimiento R5:
 
- **GPO-PoliticasContrasenas:** longitud mínima de 10 caracteres, complejidad habilitada, bloqueo tras 3 intentos fallidos.
- **GPO-RestriccionesEmpleados:** Panel de Control y CMD bloqueados para GRP-EmpleadosGenerales.
- **GPO-RestriccionesSoftware:** instalación de software bloqueada para usuarios normales; GRP-SoporteTI excluido mediante Security Filtering.
- **GPO-SeguridadEquipos:** cuenta Guest deshabilitada en todos los equipos del dominio.
PC-WIN-01, PC-WIN-02 y PC-LNX-01 quedaron unidos al dominio. La integración de Linux se realizó mediante SSSD + realmd, permitiendo autenticación centralizada en entornos heterogéneos. La delegación de control para desbloqueo de cuentas quedó configurada exclusivamente para GRP-SoporteTI.
 
Un reto técnico importante fue el error KDC_ERR_SKEW por desfase horario entre SRV-AD y los clientes, causado por el uso de snapshots en VMware. Se resolvió forzando la resincronización NTP con `w32tm /resync /force` en cada equipo afectado.
 
### 3.4 Servidor web corporativo — Camilo (R7)
 
SRV-WEB quedó operativo en 172.16.65.2 con Nginx configurado para HTTPS mediante certificado autofirmado válido por 365 días. El portal corporativo de SurConnect IT Solutions es accesible desde los equipos de la LAN mediante el dominio sdmc.net, resuelto internamente por SRV-AD sin salir a Internet (Split-Horizon DNS).
 
El NAT Port Forwarding desde WAN hacia 172.16.65.2:443 quedó configurado en pfSense, permitiendo el acceso desde Internet simulado. El redireccionamiento automático de HTTP a HTTPS fue validado desde PC-WIN-01.
 
Un reto resuelto fue el problema de NAT Hairpin, donde los clientes LAN intentaban acceder a sdmc.net saliendo hacia WAN y regresando. Se resolvió configurando un registro A en SRV-AD que apunta sdmc.net directamente a la IP privada 172.16.65.2.
 
### 3.5 Servidor de archivos SMB — Camilo (R6)
 
La configuración del recurso compartido SMB en SRV-FILES fue diseñada, documentada y los comandos PowerShell verificados. Se definió la doble capa de permisos (SMB + NTFS ACL) para garantizar que únicamente GRP-SoporteTI tenga acceso al repositorio de software autorizado.
 
Sin embargo, durante la fase de validación en producción no fue posible acceder a la VM SRV-FILES debido a un fallo de autenticación en VMware: la contraseña de la máquina virtual fue rechazada por el hipervisor sin que hubiera sido modificada por el equipo. Este incidente impidió ejecutar los comandos de configuración y capturar las evidencias E-S01 a E-S04.
 
---
 
## 4. Incidente Técnico — SRV-FILES (R6)
 
### Descripción del incidente
 
Durante la fase final de implementación, la máquina virtual SRV-FILES (Windows Server 2022, zona Servidores Internos) presentó un fallo de autenticación en VMware Workstation Pro que impidió el acceso a la consola de la VM. La contraseña ingresada fue rechazada a pesar de no haber sido modificada por ningún integrante del equipo.
 
### Causa probable
 
En entornos virtualizados con VMware, un snapshot restaurado o una suspensión prolongada puede causar desincronización entre el estado guardado de la VM y las credenciales del sistema operativo huésped, especialmente en Windows Server cuando la política de contraseñas de dominio ha sido aplicada durante una sesión anterior y el equipo no completó el proceso de unión al dominio correctamente.
 
### Impacto
 
| Elemento | Impacto |
|---|---|
| Configuración SMB | No ejecutada en producción |
| Permisos NTFS | No aplicados |
| Evidencias E-S01 a E-S04 | No capturadas |
| Resto del proyecto | Sin impacto — SRV-FILES es independiente del resto de la arquitectura |
 
### Procedimiento de recuperación propuesto
 
```
1. Arrancar SRV-FILES en VMware
2. En la pantalla de login de Windows Server → Accessibility options → On-Screen Keyboard
3. Intentar con contraseña en blanco o "Sur@Connect2026!"
4. Si falla: reiniciar la VM → F8 durante arranque → Modo seguro
5. En modo seguro, iniciar sesión como administrador local
6. Restablecer contraseña: net user Administrator NuevaContraseña
7. Reiniciar normalmente y ejecutar la configuración SMB documentada
```
 
### Estado
 
El procedimiento de recuperación fue identificado pero no pudo ejecutarse antes de la fecha de entrega. La configuración SMB permanece completamente documentada y lista para implementarse en cuanto la VM sea accesible.
 
---
 
## 5. Métricas de la Implementación
 
| Métrica | Valor |
|---|---|
| Zonas de red implementadas | 4 (WAN, LAN, Servidores Internos, DMZ) |
| Máquinas virtuales desplegadas | 8 |
| Requerimientos completados | 5 de 6 |
| GPOs implementadas y validadas | 4 |
| Usuarios de dominio creados | 2 (juan.garcia, soporte.tecnico01) |
| Puertos de Active Directory habilitados en pfSense | 11 (53, 88, 123, 135, 389, 445, 636, 3268, 3269, 49152-65535) |
| Categorías de contenido bloqueadas por Squid | 4 (adultos, violencia, juegos de azar, odio) |
| Protocolos de administración remota bloqueados | 4 (TeamViewer, AnyDesk, VNC, Telnet) |
| Días de validez del certificado HTTPS | 365 |
 
---
 
## 6. Lecciones Aprendidas
 
**Snapshots y sincronización horaria:** El uso de snapshots en VMware puede causar desfase horario que rompe Kerberos. La lección es siempre ejecutar `w32tm /resync /force` después de restaurar un snapshot antes de hacer cualquier prueba de autenticación.
 
**Orden de implementación:** La dependencia entre componentes es crítica. AD DS debe estar completamente operativo antes de configurar SRV-FILES, y pfSense debe tener los puertos de AD habilitados antes de intentar unir equipos al dominio. Saltarse este orden genera errores difíciles de diagnosticar.
 
**Documentación paralela a la implementación:** Documentar los comandos y configuraciones mientras se implementa, no después, redujo significativamente el tiempo de redacción del wiki y permitió identificar inconsistencias entre lo planeado y lo ejecutado.
 
**Squid sin SSL Inspection:** La decisión de filtrar por SNI en lugar de implementar SSL Inspection simplificó considerablemente la configuración al eliminar la necesidad de distribuir certificados CA a todos los equipos cliente, sin sacrificar la capacidad de bloquear dominios HTTPS.
 
**Gestión de credenciales en VMs:** El incidente de SRV-FILES evidencia la importancia de documentar y centralizar las credenciales de cada VM desde el momento de su creación, y de verificar el acceso a todas las VMs antes de la fase final de implementación.
 
---
 
## 7. Conclusión del Análisis
 
La implementación de la red empresarial de SurConnect IT Solutions cumplió con los objetivos principales del proyecto. La arquitectura de segmentación por zonas quedó operativa y verificada, el principio de mínimo privilegio fue aplicado consistentemente en todas las reglas de firewall, la autenticación centralizada con AD DS y las GPOs quedaron funcionando correctamente, y el portal corporativo es accesible de forma segura desde la LAN y desde Internet simulado.
 
El único requerimiento que no alcanzó validación en producción fue R6 (SMB), afectado por un incidente técnico ajeno a errores de diseño o configuración. La solución está completamente documentada y es reproducible en cuanto la VM sea accesible.
 
El proyecto demuestra que es posible implementar una infraestructura de red empresarial segura y segmentada en un entorno virtualizado con herramientas de código abierto (pfSense, Ubuntu) y licencias académicas (Windows Server 2022), aplicando estándares de la industria como Kerberos v5, SMB con ACLs, HTTPS con TLS y filtrado de contenido por categorías.
 