## SurConnect IT Solutions

**Dominio corporativo:**  
sdmc.net

## Descripción de zonas de seguridad  
* Zona WAN / Internet: conexión al ISP. Representa la red externa no confiable. El firewall aplica NAT para ocultar el espacio de direccionamiento interno.  
* Zona LAN (172.16.0.0/18): red interna donde operan los equipos de los empleados. Acceso a Internet filtrado por proxy transparente. Todos los equipos se autentican contra Active Directory.  
* Zona Servidores Internos (172.16.64.0/24): aloja los servidores que NO deben ser accesibles directamente desde Internet. Acceso permitido solo desde la LAN y el firewall para administración.  
* Zona DMZ (172.16.65.0/24): aloja los servidores accesibles desde la LAN o Internet de forma controlada (servidor web corporativo, DNS de dominio, proxy de contenido).  
* Cabe destacar que la arquitectura ya incorpora, desde su diseño, los servicios que se implementarán en etapas posteriores: Active Directory para la autenticación centralizada de todos los equipos de la LAN (R5) y proxy transparente para el filtrado de contenido web en la misma zona (R3). Esta coherencia entre la propuesta de arquitectura y la implementación futura garantiza que las decisiones de diseño tomadas en esta entrega soporten directamente los requerimientos de seguridad del proyecto.