## Conclusiones 

- pfSense permite aplicar el principio de mínimo privilegio entre todas las zonas de SurConnect IT Solutions de forma eficiente y auditable.
- Squid + SquidGuard proporciona filtrado de contenido web por categorías que supera las capacidades de un firewall de paquetes, respondiendo al requerimiento R3.
- Las reglas de puertos de Active Directory son críticas para que el dominio sdmc.net funcione correctamente con el firewall activo.
- La segmentación en zonas garantiza que un compromiso en una zona no se propague a las demás.
- El servidor web en la DMZ es accesible desde Internet y LAN bajo el dominio sdmc.net, cumpliendo R7.

## Referencias 

- [1] Netgate. (2024). *pfSense Documentation*. https://docs.netgate.com/pfsense/en/latest/
- [2] Squid Project. (2024). *Squid Proxy Cache*. http://www.squid-cache.org/Doc/
- [3] Shallalist. (2024). *Shallalist URL Blacklist*. http://www.shallalist.de/
- [4] RFC 4251. (2006). *The Secure Shell (SSH) Protocol Architecture*. https://datatracker.ietf.org/doc/html/rfc4251
- [5] Microsoft. (2024). *Active Directory Domain Services*. https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/
- [6] Tanenbaum, A. & Wetherall, D. (2011). *Computer Networks* (5.a ed.). Prentice Hall.
- [7] Stallings, W. (2016). *Network Security Essentials* (6.a ed.). Pearson.