# Conclusiones y Referencias
 
Responsable: Sara Santacruz Corredor  
Asignatura: Redes y Comunicación de Datos — 2026-1  
Empresa: SurConnect IT Solutions  
Dominio: sdmc.net
 
---
 
## Conclusiones
 
### 1. La segmentación por zonas es la base de cualquier arquitectura segura
 
La decisión de dividir la red en cuatro zonas diferenciadas (WAN, LAN, Servidores Internos, DMZ) con pfSense como único punto de interconexión demostró ser la decisión arquitectónica más importante del proyecto. Sin esta segmentación, cualquier compromiso de un equipo cliente de la LAN podría propagarse directamente a los servidores internos. Con ella, un atacante que comprometa un equipo de la LAN no puede alcanzar SRV-AD ni SRV-FILES porque pfSense bloquea ese tráfico por defecto. Esta es la aplicación práctica del principio de defensa en profundidad.
 
### 2. El principio de mínimo privilegio no es solo una política, es una decisión técnica concreta
 
Aplicar mínimo privilegio significó tomar decisiones específicas: solo SSH y RDP para administración remota, solo HTTPS hacia la DMZ desde la LAN, solo DNS desde la DMZ hacia los Servidores Internos. Cada una de esas decisiones requirió entender qué protocolo usa cada servicio, en qué capa opera y por qué puerto. El proyecto demostró que este principio no es una declaración de intención sino una lista concreta de reglas de firewall que hay que saber justificar técnicamente.
 
### 3. La autenticación centralizada resuelve problemas que la administración local no puede
 
Antes de AD DS, cada equipo gestionaba sus propias credenciales. Con AD DS operativo, una sola política de contraseñas aplica a toda la organización, un solo grupo controla el acceso al repositorio de software, y una sola delegación define quién puede desbloquear cuentas. La escalabilidad de este modelo es evidente: agregar un empleado nuevo al dominio toma segundos; hacerlo en un modelo local requeriría configurar cada equipo individualmente.
 
### 4. El firewall de paquetes y el proxy son complementarios, no intercambiables
 
Una de las preguntas guía del proyecto planteaba la diferencia entre ambos. La conclusión práctica es que pfSense como firewall de paquetes puede bloquear un puerto o una IP, pero no puede distinguir entre YouTube y un portal educativo porque ambos usan HTTPS en el puerto 443. Squid + SquidGuard resuelve exactamente ese problema operando en capa 7, inspeccionando el dominio por SNI sin necesidad de descifrar el tráfico. Ambas capas son necesarias y se complementan.
 
### 5. Las dependencias entre componentes deben planificarse desde el diseño
 
El proyecto evidenció que el orden de implementación no es arbitrario. pfSense debe estar configurado con los puertos de Active Directory antes de intentar unir equipos al dominio. SRV-AD debe estar operativo antes de configurar SRV-FILES. El DNS interno debe existir antes de que los clientes puedan resolver sdmc.net. Ignorar estas dependencias genera errores difíciles de diagnosticar porque el síntoma aparece en un componente diferente al que tiene el problema real.
 
### 6. La virtualización es una herramienta válida y suficiente para implementar arquitecturas empresariales reales
 
VMware Workstation Pro permitió replicar con fidelidad una arquitectura que en producción requeriría hardware dedicado por zona. Las cuatro redes virtuales aisladas, el firewall con cuatro interfaces, los ocho sistemas operativos corriendo simultáneamente — todo funcionó sobre un único equipo físico. Esto demuestra que las limitaciones del laboratorio no son una excusa para simplificar el diseño: la arquitectura implementada es la misma que se usaría en un entorno real, solo que virtualizada.
 
---
 
## Referencias
 
### Documentación oficial
 
- pfSense Documentation. (2024). *Firewall Rules*. Netgate. https://docs.netgate.com/pfsense/en/latest/firewall/index.html
- pfSense Documentation. (2024). *Squid Package*. Netgate. https://docs.netgate.com/pfsense/en/latest/packages/cache-proxy/squid.html
- Microsoft. (2024). *Active Directory Domain Services Overview*. Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
- Microsoft. (2024). *Group Policy Overview*. Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview
- Microsoft. (2024). *Kerberos Authentication Overview*. Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview
- Ubuntu. (2024). *Ubuntu Server 22.04 LTS Documentation*. Canonical. https://ubuntu.com/server/docs
- Nginx. (2024). *Nginx Documentation — Configuring HTTPS servers*. https://nginx.org/en/docs/http/configuring_https_servers.html
### Estándares y marcos de referencia
 
- NIST. (2020). *NIST Special Publication 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy*. National Institute of Standards and Technology. https://csrc.nist.gov/publications/detail/sp/800-41/rev-1/final
- IETF. (2005). *RFC 4120: The Kerberos Network Authentication Service (V5)*. https://www.rfc-editor.org/rfc/rfc4120
- IETF. (1998). *RFC 2317: Classless IN-ADDR.ARPA Delegation*. https://www.rfc-editor.org/rfc/rfc2317
- IETF. (2011). *RFC 6125: Representation and Verification of Domain-Based Application Service Identity within Internet Public Key Infrastructure*. https://www.rfc-editor.org/rfc/rfc6125
### Herramientas utilizadas
 
| Herramienta | Versión | Uso en el proyecto |
|---|---|---|
| VMware Workstation Pro | 17.x | Hipervisor — entorno virtualizado |
| pfSense CE | 2.7.x | Firewall, router, NAT, proxy |
| Squid | 6.x (integrado en pfSense) | Proxy caché HTTP/HTTPS |
| SquidGuard | 1.6 (integrado en pfSense) | Filtrado de contenido por categorías |
| Windows Server 2022 | 21H2 | SRV-AD, SRV-FILES, SRV-DHCP |
| Ubuntu Server | 22.04 LTS | SRV-WEB |
| Ubuntu Desktop | 22.04 LTS | PC-LNX-01 |
| Windows 11 Pro | 23H2 | PC-WIN-01, PC-WIN-02 |
| Nginx | 1.18.x | Servidor web corporativo |
| OpenSSL | 3.x | Generación de certificado HTTPS autofirmado |
| SSSD + realmd | 2.x | Integración de Linux al dominio AD |
| Shallalist | 2024 | Blacklist de categorías para SquidGuard |
 