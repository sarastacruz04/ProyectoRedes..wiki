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
4. Métricas de la Implementación
5. Lecciones Aprendidas
6. Conclusión del Análisis
---
 
## 1. Resumen Ejecutivo
 
El proyecto de diseño e implementación de la red empresarial de SurConnect IT Solutions logró implementar y validar de forma exitosa la totalidad de la arquitectura propuesta: segmentación por zonas, autenticación centralizada, filtrado de contenido web, control de acceso perimetral, repositorio de software restringido por grupo y portal corporativo en la DMZ. Los seis requerimientos técnicos principales (R2, R3, R5, R6, R7 y la infraestructura base) quedaron completamente operativos y validados en el entorno de laboratorio.
 
---
 
## 2. Cumplimiento de Requerimientos
 
| Requerimiento | Descripción | Estado | Evidencia |
|---|---|---|---|
| Infraestructura base | Redes virtuales, VMs, pfSense con 4 interfaces | ✅ Completado | E-M01 a E-M08 |
| R2 — Control de administración remota | Solo SSH (22) y RDP (3389); bloqueo de TeamViewer, AnyDesk, VNC | ✅ Completado | Reglas pfSense OPT1/OPT2 |
| R3 — Filtrado de contenido web | Squid + SquidGuard en pfSense, bloqueo por categorías | ✅ Completado | Configuración Squid activa |
| R5 — Autenticación centralizada y GPOs | AD DS en SRV-AD, 4 GPOs, delegación SoporteTI | ✅ Completado | E-01 a E-12 |
| R6 — Repositorio SMB | Share SMB restringido a GRP-SoporteTI en SRV-FILES, acceso denegado a empleados normales | ✅ Completado | E-S01 a E-S04 |
| R7 — Servidor web corporativo en DMZ | Nginx + HTTPS en SRV-WEB, NAT desde WAN, DNS interno | ✅ Completado | E-W01 a E-W04 |
 
**Tasa de cumplimiento: 6/6 requerimientos validados en producción (100%)**
 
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
 
El recurso compartido SMB en SRV-FILES quedó configurado y validado con doble capa de permisos (SMB + NTFS ACL). Se verificó que el usuario soporte.tecnico01 (miembro de GRP-SoporteTI) accede correctamente al repositorio desde PC-WIN-02 y puede ver el instalador de prueba (7z2601-x64.exe). El usuario juan.garcia recibió el error de acceso denegado esperado al intentar acceder desde PC-WIN-01, confirmando que la restricción por grupo funciona correctamente.
 
---
 
## 4. Métricas de la Implementación
 
| Métrica | Valor |
|---|---|
| Zonas de red implementadas | 4 (WAN, LAN, Servidores Internos, DMZ) |
| Máquinas virtuales desplegadas | 8 |
| Requerimientos completados | 6 de 6 |
| GPOs implementadas y validadas | 4 |
| Usuarios de dominio creados | 2 (juan.garcia, soporte.tecnico01) |
| Puertos de Active Directory habilitados en pfSense | 11 (53, 88, 123, 135, 389, 445, 636, 3268, 3269, 49152-65535) |
| Categorías de contenido bloqueadas por Squid | 4 (adultos, violencia, juegos de azar, odio) |
| Protocolos de administración remota bloqueados | 4 (TeamViewer, AnyDesk, VNC, Telnet) |
| Días de validez del certificado HTTPS | 365 |
 
---
 
## 5. Lecciones Aprendidas
 
**Snapshots y sincronización horaria:** El uso de snapshots en VMware puede causar desfase horario que rompe Kerberos. La lección es siempre ejecutar `w32tm /resync /force` después de restaurar un snapshot antes de hacer cualquier prueba de autenticación.
 
**Orden de implementación:** La dependencia entre componentes es crítica. AD DS debe estar completamente operativo antes de configurar SRV-FILES, y pfSense debe tener los puertos de AD habilitados antes de intentar unir equipos al dominio. Saltarse este orden genera errores difíciles de diagnosticar.
 
**Documentación paralela a la implementación:** Documentar los comandos y configuraciones mientras se implementa, no después, redujo significativamente el tiempo de redacción del wiki y permitió identificar inconsistencias entre lo planeado y lo ejecutado.
 
**Squid sin SSL Inspection:** La decisión de filtrar por SNI en lugar de implementar SSL Inspection simplificó considerablemente la configuración al eliminar la necesidad de distribuir certificados CA a todos los equipos cliente, sin sacrificar la capacidad de bloquear dominios HTTPS.
 
**Doble capa de permisos en SMB:** Aplicar permisos tanto a nivel de share SMB como a nivel de NTFS ACL garantiza que el acceso esté restringido independientemente del método por el que un usuario intente acceder al recurso. Una sola capa no es suficiente en entornos con Active Directory.
 
---
 
## 6. Conclusión del Análisis
 
La implementación de la red empresarial de SurConnect IT Solutions cumplió al 100% con los objetivos del proyecto. La arquitectura de segmentación por zonas quedó operativa y verificada, el principio de mínimo privilegio fue aplicado consistentemente en todas las reglas de firewall, la autenticación centralizada con AD DS y las GPOs quedaron funcionando correctamente en equipos Windows y Linux, el repositorio de software quedó restringido exclusivamente al grupo de Soporte TI, y el portal corporativo es accesible de forma segura desde la LAN y desde Internet simulado.
 
El proyecto demuestra que es posible implementar una infraestructura de red empresarial segura y segmentada en un entorno virtualizado con herramientas de código abierto (pfSense, Ubuntu) y licencias académicas (Windows Server 2022), aplicando estándares de la industria como Kerberos v5, SMB con ACLs, HTTPS con TLS y filtrado de contenido por categorías.
 
---
 
*Documentado por: Sara Santacruz Corredor*  
*Asignatura: Redes y Comunicación de Datos — 2026-1*  
*Empresa: SurConnect IT Solutions*  
*Dominio: sdmc.net*
 