### Justificación que se ve en la tabla
* FW-PFSENSE -> Solución open-source robusta con IU grafica. Soporta reglas por zona, NAT y Squid/SquidGuard para filtrado de contenido. Alternativa viable a hardware propietario costoso.  
* SRV-AD -> Estándar de industria para autenticación centralizada en entornos Windows. Permite implementar GPO del R5 de forma nativa. Kerberos requiere sincronización horaria, provista directamente por el servidor NTP integrado en pfSense.  
* SRV-FILES -> Mismo ecosistema que el AD, permite integración nativa de permisos NTFS por grupo (solo grupo Soporte TI puede acceder al recurso compartido).  
* SRV-DHCP -> Puede consolidarse como rol adicional en SRV-AD para optimizar recursos de virtualización.  
* SRV-WEB -> Linux es más liviano y tiene menor superficie de ataque para servidores web expuestos en DMZ. Ubuntu LTS garantiza soporte de seguridad a largo plazo.  
* SRV-PROXY -> Proxy transparente que intercepta tráfico HTTP/HTTPS de la LAN. SquidGuard permite bloqueo por categorías (adultos, redes sociales, etc.) según R3.  
* PC-WIN-01 -> Equipo representativo de usuario normal unido al dominio. Recibe GPO restrictivas: sin Panel de Control, sin CMD, sin instalación de software.  
* PC-WIN-02 -> Equipo representativo del grupo Soporte TI. Puede instalar software desde SRV-FILES vía SMB y desbloquear cuentas de usuario.  
* PC-LNX-01 -> Demuestra entorno heterogéneo (Windows + Linux). Se une al dominio AD mediante SSSD, permitiendo autenticación centralizada en equipos Linux.  

### Dispositivo de control de acceso — pfSense  
Se selecciona pfSense 2.7 (FreeBSD) como firewall/router perimetral.  
* Solución open-source robusta, con interfaz grafica web para gestión de reglas.  
* Permite configurar múltiples interfaces, una por zona de seguridad.  
* Soporta NAT, reglas de acceso inter-zona, y tiene integración nativa de Squid y SquidGuard para filtrado de contenido web (R3).  
* Se virtualiza como VM con cuatro adaptadores de red virtuales (WAN, LAN, Internos, DMZ).  
* Alternativa viable y probada en entornos empresariales sin costo de licenciamiento.  

