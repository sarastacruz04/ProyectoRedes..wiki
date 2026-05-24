<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">5.4 Autenticación Centralizada y Políticas de Grupo</h1>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Responsable:</strong> Sara Santacruz Corredor<br>
<strong>Requerimiento cubierto:</strong> R5 — Autenticación centralizada y políticas de acceso por rol<br>
<strong>Servidor principal:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">SRV-AD</code> — IP <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">172.16.64.2</code> — Windows Server 2022 — Zona Servidores Internos<br>
<strong>Dominio:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">sdmc.net</code></p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Tabla de Contenido</h2>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#1-objetivo-general">Objetivo General</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#2-justificaci%C3%B3n-t%C3%A9cnica">Justificación Técnica</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#3-arquitectura-relacionada-y-dependencias">Arquitectura Relacionada y Dependencias</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#4-dise%C3%B1o-del-active-directory">Diseño del Active Directory</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#5-requisitos-previos">Requisitos Previos</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#6-fase-1--instalaci%C3%B3n-del-rol-ad-ds">Fase 1 — Instalación del rol AD DS</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#7-fase-2--promoci%C3%B3n-a-controlador-de-dominio">Fase 2 — Promoción a Controlador de Dominio</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#8-fase-3--verificaci%C3%B3n-post-instalaci%C3%B3n">Fase 3 — Verificación Post-Instalación</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#9-fase-4--creaci%C3%B3n-de-la-estructura-de-ous">Fase 4 — Creación de la Estructura de OUs</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#10-fase-5--creaci%C3%B3n-de-grupos-y-usuarios">Fase 5 — Creación de Grupos y Usuarios</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#11-fase-6--uni%C3%B3n-de-equipos-al-dominio">Fase 6 — Unión de Equipos al Dominio</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#12-tabla-maestra-de-gpos">Tabla Maestra de GPOs</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#13-fase-7--configuraci%C3%B3n-de-gpos">Fase 7 — Configuración de GPOs</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#14-fase-8--delegaci%C3%B3n-de-control-para-soporteti">Fase 8 — Delegación de Control para SoporteTI</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#15-validaci%C3%B3n-y-comandos-de-verificaci%C3%B3n">Validación y Comandos de Verificación</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#16-evidencias-a-capturar">Evidencias a Capturar</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#17-troubleshooting-com%C3%BAn">Troubleshooting Común</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#18-buenas-pr%C3%A1cticas">Buenas Prácticas</a></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#19-conclusi%C3%B3n-t%C3%A9cnica">Conclusión Técnica</a></li>
</ol>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">1. Objetivo General</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Implementar en <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">SRV-AD</code> (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">172.16.64.2</code>) el servicio de <strong>Active Directory Domain Services (AD DS)</strong> para proveer autenticación centralizada con dominio <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">sdmc.net</code> a todos los equipos de la zona LAN (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">172.16.0.0/18</code>), y configurar mediante <strong>Directivas de Grupo (GPOs)</strong> las siete políticas de seguridad diferenciadas por rol exigidas en el requerimiento R5 del enunciado oficial.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">2. Justificación Técnica</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Antes de esta implementación, SurConnect IT Solutions carecía de autenticación centralizada: cada equipo gestionaba sus propias credenciales locales. Este modelo presenta múltiples riesgos:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Inconsistencia de credenciales:</strong> un empleado podría tener contraseñas distintas en cada máquina.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Imposibilidad de aplicar políticas uniformes:</strong> sin un directorio central, no existe mecanismo estándar para imponer complejidad de contraseña, bloqueo de cuentas ni restricciones de interfaz en todos los equipos simultáneamente.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2"><strong>Ausencia de control por rol:</strong> no se puede diferenciar técnicamente entre un empleado normal y un analista de soporte técnico.</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Active Directory Domain Services</strong> resuelve estos problemas mediante:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Problema | Solución AD DS
-- | --
Credenciales dispersas | Directorio centralizado con autenticación Kerberos v5
Sin políticas uniformes | GPOs vinculadas a OUs aplicadas automáticamente al inicio de sesión
Sin diferenciación de roles | Grupos de seguridad con políticas diferenciadas por OU
Auditoría imposible | Registro centralizado de eventos de autenticación

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">El diseño es escalable: la estructura de OUs permite agregar nuevos departamentos, la separación de GPOs por función facilita el mantenimiento y auditoría, y la delegación de control implementa el principio de mínimo privilegio.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Documentado por:</strong> Sara Santacruz Corredor<br>
<strong>Asignatura:</strong> Redes y Comunicación de Datos — 2026-1<br>
<strong>Empresa:</strong> SurConnect IT Solutions<br>
<strong>Servidor:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">SRV-AD</code> · <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">172.16.64.2</code> · Windows Server 2022<br>
<strong>Dominio:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">sdmc.net</code></p></blockquote><!--EndFragment-->
</body>
</html>5.4 Autenticación Centralizada y Políticas de Grupo

Responsable: Sara Santacruz Corredor
Requerimiento cubierto: R5 — Autenticación centralizada y políticas de acceso por rol
Servidor principal: SRV-AD — IP 172.16.64.2 — Windows Server 2022 — Zona Servidores Internos
Dominio: sdmc.net


Tabla de Contenido

[Objetivo General](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#1-objetivo-general)
[Justificación Técnica](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#2-justificaci%C3%B3n-t%C3%A9cnica)
[Arquitectura Relacionada y Dependencias](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#3-arquitectura-relacionada-y-dependencias)
[Diseño del Active Directory](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#4-dise%C3%B1o-del-active-directory)
[Requisitos Previos](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#5-requisitos-previos)
[Fase 1 — Instalación del rol AD DS](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#6-fase-1--instalaci%C3%B3n-del-rol-ad-ds)
[Fase 2 — Promoción a Controlador de Dominio](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#7-fase-2--promoci%C3%B3n-a-controlador-de-dominio)
[Fase 3 — Verificación Post-Instalación](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#8-fase-3--verificaci%C3%B3n-post-instalaci%C3%B3n)
[Fase 4 — Creación de la Estructura de OUs](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#9-fase-4--creaci%C3%B3n-de-la-estructura-de-ous)
[Fase 5 — Creación de Grupos y Usuarios](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#10-fase-5--creaci%C3%B3n-de-grupos-y-usuarios)
[Fase 6 — Unión de Equipos al Dominio](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#11-fase-6--uni%C3%B3n-de-equipos-al-dominio)
[Tabla Maestra de GPOs](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#12-tabla-maestra-de-gpos)
[Fase 7 — Configuración de GPOs](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#13-fase-7--configuraci%C3%B3n-de-gpos)
[Fase 8 — Delegación de Control para SoporteTI](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#14-fase-8--delegaci%C3%B3n-de-control-para-soporteti)
[Validación y Comandos de Verificación](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#15-validaci%C3%B3n-y-comandos-de-verificaci%C3%B3n)
[Evidencias a Capturar](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#16-evidencias-a-capturar)
[Troubleshooting Común](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#17-troubleshooting-com%C3%BAn)
[Buenas Prácticas](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#18-buenas-pr%C3%A1cticas)
[Conclusión Técnica](https://github.com/sarastacruz04/ProyectoRedes./wiki/Active-Directory-R5/_edit#19-conclusi%C3%B3n-t%C3%A9cnica)


1. Objetivo General
Implementar en SRV-AD (172.16.64.2) el servicio de Active Directory Domain Services (AD DS) para proveer autenticación centralizada con dominio sdmc.net a todos los equipos de la zona LAN (172.16.0.0/18), y configurar mediante Directivas de Grupo (GPOs) las siete políticas de seguridad diferenciadas por rol exigidas en el requerimiento R5 del enunciado oficial.

2. Justificación Técnica
Antes de esta implementación, SurConnect IT Solutions carecía de autenticación centralizada: cada equipo gestionaba sus propias credenciales locales. Este modelo presenta múltiples riesgos:

Inconsistencia de credenciales: un empleado podría tener contraseñas distintas en cada máquina.
Imposibilidad de aplicar políticas uniformes: sin un directorio central, no existe mecanismo estándar para imponer complejidad de contraseña, bloqueo de cuentas ni restricciones de interfaz en todos los equipos simultáneamente.
Ausencia de control por rol: no se puede diferenciar técnicamente entre un empleado normal y un analista de soporte técnico.

Active Directory Domain Services resuelve estos problemas mediante:
ProblemaSolución AD DSCredenciales dispersasDirectorio centralizado con autenticación Kerberos v5Sin políticas uniformesGPOs vinculadas a OUs aplicadas automáticamente al inicio de sesiónSin diferenciación de rolesGrupos de seguridad con políticas diferenciadas por OUAuditoría imposibleRegistro centralizado de eventos de autenticación
¿Por qué Windows Server 2022 y no OpenLDAP?
El enunciado (R4) permite seleccionar el SO justificando la decisión. Se elige Windows Server 2022 porque el ecosistema de clientes es Windows 11, lo que permite integración nativa de GPOs, Kerberos y NTLM sin configuración adicional. OpenLDAP requeriría Samba + Winbind para compatibilidad completa con GPOs en clientes Windows, añadiendo complejidad innecesaria para este proyecto.

3. Arquitectura Relacionada y Dependencias
[ LAN: 172.16.0.0/18 ]                   [ Servidores Internos: 172.16.64.0/24 ]
  PC-WIN-01 (172.16.0.x) ──────────────► SRV-AD (172.16.64.2)  ← dominio sdmc.net
  PC-WIN-02 (172.16.0.x) ──────────────► AD DS + DNS + GPO
  PC-LNX-01 (172.16.0.x) ──────────────► SSSD / realm join
         │
         ▼
  FW-PFSENSE (172.16.0.1 / 172.16.64.1)

Nota sobre arquitectura de proxy: El filtrado de contenido web (R3) se implementa mediante Squid + SquidGuard instalados directamente en pfSense como paquetes. No existe un servidor SRV-PROXY separado. Los clientes autenticados en el dominio acceden a Internet a través de pfSense de forma transparente.

Dependencias con otros integrantes del equipo
DependenciaResponsableImpacto en 5.4pfSense debe permitir tráfico LAN (172.16.0.0/18) → SRV-AD (172.16.64.2) en todos los puertos ADDiego (5.3)Sin estas reglas, los clientes no pueden unirse al dominio ni autenticarseSRV-DHCP debe asignar 172.16.64.2 como DNS primario a los clientes LANInfraestructura (5.2)Sin DNS apuntando a SRV-AD, la unión al dominio fallaSRV-FILES (172.16.64.3) debe integrarse al dominio sdmc.netCamilo (5.5)Dependencia de que SRV-AD esté operativo primero
Puertos requeridos en pfSense — LAN → SRV-AD (172.16.64.2)
PuertoProtocoloServicio ADMotivo53TCP y UDPDNSResolución de nombres del dominio sdmc.net88TCP y UDPKerberos v5Autenticación de usuarios y equipos al dominio123UDPNTPSincronización horaria — Kerberos exige diferencia máxima de ±5 min135TCPRPC Endpoint MapperPunto de entrada para servicios RPC de AD389TCP y UDPLDAPConsultas al directorio (usuarios, grupos, OUs)445TCPSMB / CIFSDescarga de GPOs desde SYSVOL y NETLOGON636TCPLDAPSLDAP sobre SSL3268TCPGlobal CatalogBúsquedas de objetos en el bosque completo3269TCPGlobal Catalog SSLGlobal Catalog sobre SSL49152–65535TCPRPC dinámicoHerramientas de administración remota y replicación

⚠️ Nota crítica: El puerto UDP 123 (NTP) es especialmente crítico. Un desfase horario de más de 5 minutos entre los clientes y SRV-AD provoca el error Kerberos KDC_ERR_SKEW y bloquea completamente la autenticación.


4. Diseño del Active Directory
4.1 Estructura de Unidades Organizativas (OUs)
sdmc.net
└── SURCONNECT                          ← OU raíz del proyecto
    ├── Usuarios
    │   ├── Empleados                   ← Usuarios normales (GPO restrictivas)
    │   └── SoporteTI                   ← Analistas de soporte técnico
    ├── Equipos
    │   └── EquiposLAN                  ← PC-WIN-01, PC-WIN-02, PC-LNX-01
    └── Grupos                          ← Grupos de seguridad
4.2 Grupos de Seguridad
Nombre del GrupoTipoÁmbitoDescripciónMiembros inicialesGRP-EmpleadosGeneralesSeguridadGlobalEmpleados con acceso estándarjuan.garcia, maria.lopezGRP-SoporteTISeguridadGlobalAnalistas de soporte técnico con permisos elevadossoporte.tecnico01
4.3 Usuarios de Prueba
UsernameNombre completoOUGrupoPropósitojuan.garciaJuan GarcíaEmpleadosGRP-EmpleadosGeneralesValidar GPOs restrictivassoporte.tecnico01Técnico SoporteSoporteTIGRP-SoporteTIValidar que GPOs restrictivas NO aplican
4.4 Convenciones de Nombres
ObjetoConvenciónEjemploUsuariosnombre.apellido (minúsculas)juan.garciaGruposGRP-[Nombre] (PascalCase)GRP-SoporteTIOUsPascalCase en españolEmpleados, SoporteTIGPOsGPO-[DescripcionBreve]GPO-PoliticasContrasenasComputadorasSegún 5.1 ya definidoPC-WIN-01, PC-WIN-02

5. Requisitos Previos

 SRV-AD tiene Windows Server 2022 instalado y es accesible en 172.16.64.2
 SRV-AD tiene IP estática: 172.16.64.2 / 255.255.255.0, gateway 172.16.64.1, DNS 127.0.0.1
 FW-PFSENSE permite tráfico LAN → SRV-AD en todos los puertos AD listados
 PC-WIN-01 y PC-WIN-02 tienen Windows 11 Pro en la zona LAN con DHCP activo
 PC-LNX-01 tiene Ubuntu Desktop 22.04 en la LAN
 El nombre del servidor es SRV-AD (verificar en sysdm.cpl → pestaña Nombre de equipo)
 Los clientes Windows tienen sincronización horaria activa (diferencia máxima ±5 min)

powershell# Verificar sincronización horaria en cada cliente
w32tm /query /status
w32tm /resync /force   # si no está sincronizado
Configuración de IP estática en SRV-AD
powershell# Verificar via PowerShell
Get-NetIPAddress -InterfaceAlias "Ethernet" | Select-Object IPAddress, PrefixLength
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"

6. Fase 1 — Instalación del Rol AD DS
Instalación mediante Server Manager (GUI)

Abrir Server Manager → Manage → Add Roles and Features
Installation Type → Role-based or feature-based installation → Next
Server Selection → verificar SRV-AD (172.16.64.2) → Next
Server Roles → marcar Active Directory Domain Services → Add Features → Next
Confirmation → Install — esperar 2–5 minutos
Al completarse aparecerá: "Configuration required. Installation succeeded on SRV-AD"


⚠️ La instalación del rol NO crea el dominio todavía. Eso ocurre en la Fase 2.

Instalación mediante PowerShell
powershellInstall-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools -Verbose
Get-WindowsFeature -Name AD-Domain-Services   # verificar

7. Fase 2 — Promoción a Controlador de Dominio
Iniciar el asistente
Desde Server Manager: clic en la bandera amarilla → "Promote this server to a domain controller"
Configuración del asistente
Deployment Configuration:

Seleccionar "Add a new forest"
Root domain name: sdmc.net

Domain Controller Options:

Forest/Domain functional level: Windows Server 2016
Dejar marcados: ✅ DNS server, ✅ Global Catalog (GC)
DSRM Password: Sur@Connect2026! ← guardar esta contraseña

Additional Options:

NetBIOS domain name: SDMC (se completa automáticamente)

Paths — dejar valores predeterminados:

Database & Log: C:\Windows\NTDS
SYSVOL: C:\Windows\SYSVOL


El servidor se reiniciará automáticamente. Después del reinicio aparecerá SDMC\Administrator en la pantalla de login.

Verificación post-reinicio
powershellGet-Service -Name "NTDS" | Select-Object Name, Status, StartType
Get-ADDomain | Select-Object Name, NetBIOSName, DNSRoot, PDCEmulator
Get-ADDomainController | Select-Object Name, IPv4Address, IsGlobalCatalog, OperationMasterRoles
Salida esperada de Get-ADDomain:
Name        : sdmc
NetBIOSName : SDMC
DNSRoot     : sdmc.net
PDCEmulator : SRV-AD.sdmc.net

8. Fase 3 — Verificación Post-Instalación
Verificar los cinco roles FSMO
powershellnetdom query fsmo
Salida esperada (todos en SRV-AD.sdmc.net):
Schema master               SRV-AD.sdmc.net
Domain naming master        SRV-AD.sdmc.net
PDC                         SRV-AD.sdmc.net
RID pool manager            SRV-AD.sdmc.net
Infrastructure master       SRV-AD.sdmc.net
Verificar el servicio DNS
powershellGet-DnsServerZone | Select-Object ZoneName, ZoneType, IsDsIntegrated
Deben aparecer: sdmc.net (Primary, DS-integrated) y la zona reversa 64.16.172.in-addr.arpa.
Diagnóstico completo
powershelldcdiag /test:connectivity /test:DNS /test:services
Todos los tests deben mostrar passed.

9. Fase 4 — Creación de la Estructura de OUs
Abrir ADUC: Win + R → dsa.msc
Creación vía PowerShell
powershellNew-ADOrganizationalUnit -Name "SURCONNECT" -Path "DC=sdmc,DC=net" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name "Usuarios"   -Path "OU=SURCONNECT,DC=sdmc,DC=net"
New-ADOrganizationalUnit -Name "Empleados"  -Path "OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net"
New-ADOrganizationalUnit -Name "SoporteTI"  -Path "OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net"
New-ADOrganizationalUnit -Name "Equipos"    -Path "OU=SURCONNECT,DC=sdmc,DC=net"
New-ADOrganizationalUnit -Name "EquiposLAN" -Path "OU=Equipos,OU=SURCONNECT,DC=sdmc,DC=net"
New-ADOrganizationalUnit -Name "Grupos"     -Path "OU=SURCONNECT,DC=sdmc,DC=net"

# Verificar
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=SURCONNECT,DC=sdmc,DC=net" |
    Select-Object Name, DistinguishedName | Format-Table -AutoSize

10. Fase 5 — Creación de Grupos y Usuarios
Grupos de seguridad
powershellNew-ADGroup -Name "GRP-EmpleadosGenerales" `
    -GroupScope Global -GroupCategory Security `
    -Path "OU=Grupos,OU=SURCONNECT,DC=sdmc,DC=net" `
    -Description "Empleados con acceso estándar a la red corporativa"

New-ADGroup -Name "GRP-SoporteTI" `
    -GroupScope Global -GroupCategory Security `
    -Path "OU=Grupos,OU=SURCONNECT,DC=sdmc,DC=net" `
    -Description "Analistas de soporte técnico con permisos elevados"
Usuarios de prueba
powershell$Password = ConvertTo-SecureString "Sur@Connect2026!" -AsPlainText -Force

New-ADUser -Name "Juan García" `
    -GivenName "Juan" -Surname "García" `
    -SamAccountName "juan.garcia" `
    -UserPrincipalName "juan.garcia@sdmc.net" `
    -Path "OU=Empleados,OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net" `
    -AccountPassword $Password -Enabled $true -PasswordNeverExpires $true

New-ADUser -Name "Soporte Tecnico01" `
    -GivenName "Técnico" -Surname "Soporte01" `
    -SamAccountName "soporte.tecnico01" `
    -UserPrincipalName "soporte.tecnico01@sdmc.net" `
    -Path "OU=SoporteTI,OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net" `
    -AccountPassword $Password -Enabled $true -PasswordNeverExpires $true
Agregar usuarios a grupos
powershellAdd-ADGroupMember -Identity "GRP-EmpleadosGenerales" -Members "juan.garcia"
Add-ADGroupMember -Identity "GRP-SoporteTI"          -Members "soporte.tecnico01"

# Verificar
Get-ADGroupMember -Identity "GRP-EmpleadosGenerales" | Select-Object Name, SamAccountName
Get-ADGroupMember -Identity "GRP-SoporteTI"          | Select-Object Name, SamAccountName

11. Fase 6 — Unión de Equipos al Dominio
Verificación previa en los clientes
cmdipconfig /all                    # verificar DNS = 172.16.64.2
ping 172.16.64.2
nslookup sdmc.net 172.16.64.2
Unir PC-WIN-01 y PC-WIN-02 (Windows 11)
GUI: Configuración → Sistema → Acerca de → Cambiar el nombre (avanzado) → Dominio: sdmc.net
PowerShell:
powershellAdd-Computer -DomainName "sdmc.net" -Credential (Get-Credential) -Restart -Force
Mover objetos a la OU EquiposLAN
powershellGet-ADComputer -Identity "PC-WIN-01" |
    Move-ADObject -TargetPath "OU=EquiposLAN,OU=Equipos,OU=SURCONNECT,DC=sdmc,DC=net"
Get-ADComputer -Identity "PC-WIN-02" |
    Move-ADObject -TargetPath "OU=EquiposLAN,OU=Equipos,OU=SURCONNECT,DC=sdmc,DC=net"
Unir PC-LNX-01 al dominio (Ubuntu 22.04)
bashsudo apt-get update
sudo apt-get install -y realmd sssd sssd-tools sssd-ad \
    adcli krb5-user samba-common packagekit
# Durante krb5-user ingresar REALM: SDMC.NET

realm discover sdmc.net
sudo realm join --user=Administrator sdmc.net
realm list   # verificar: configured: kerberos-member

sudo systemctl status sssd
id juan.garcia@sdmc.net   # probar autenticación

# Habilitar creación automática de home al primer login
sudo bash -c 'echo "session required pam_mkhomedir.so skel=/etc/skel/ umask=0022" >> /etc/pam.d/common-session'

Nota: Las GPOs de Windows no se aplican nativamente en Linux. PC-LNX-01 demuestra autenticación centralizada multiplataforma.


12. Tabla Maestra de GPOs
#Nombre GPOVinculada aConfig.Políticas incluidasGrupos afectados1GPO-PoliticasContrasenassdmc.net (dominio raíz)Computer ConfigLongitud mínima 10, complejidad, bloqueo tras 3 intentosTodos los usuarios del dominio2GPO-RestriccionesEmpleadosOU=EmpleadosUser ConfigDeshabilitar Panel de Control, deshabilitar CMDSolo GRP-EmpleadosGenerales3GPO-RestriccionesSoftwareOU=SURCONNECTUser ConfigRestringir instalación de softwareTodos EXCEPTO GRP-SoporteTI (Security Filtering)4GPO-SeguridadEquiposOU=EquiposLANComputer ConfigDeshabilitar cuenta de invitadoTodas las computadoras

⚠️ Nota técnica crítica: Las políticas de contraseñas (GPO #1) DEBEN vincularse al dominio raíz, no a una OU. Una GPO vinculada a una OU solo afecta contraseñas de cuentas locales, no las cuentas de dominio.

GPO Condicional — Certificado CA de Squid (integración con 5.3)

Estado: Condicional — se implementa únicamente si Diego habilita SSL Inspection en Squid. Coordinar antes de implementar.

#Nombre GPOVinculada aConfig.Política5GPO-CertificadoSquidOU=EquiposLANComputer ConfigInstalar certificado CA de pfSense en Trusted Root CAs
Ruta en Group Policy Management Editor:
Computer Configuration → Policies → Windows Settings
  → Security Settings → Public Key Policies
    → Trusted Root Certification Authorities → clic derecho → Import...

13. Fase 7 — Configuración de GPOs
Abrir GPMC: Win + R → gpmc.msc
13.1 GPO-PoliticasContrasenas
Vincular a: sdmc.net (dominio raíz) → clic derecho → Create a GPO in this domain, and Link it here...
Ruta Password Policy:
Computer Configuration → Policies → Windows Settings
  → Security Settings → Account Policies → Password Policy
ConfiguraciónValorEnforce password history5 passwords rememberedMaximum password age90 daysMinimum password age1 dayMinimum password length10 characters ✅ R5Password must meet complexity requirementsEnabled ✅ R5Store passwords using reversible encryptionDisabled
Ruta Account Lockout Policy:
Computer Configuration → Policies → Windows Settings
  → Security Settings → Account Policies → Account Lockout Policy
ConfiguraciónValorJustificaciónAccount lockout threshold3 invalid logon attempts✅ R5Account lockout duration0 (desbloqueo manual)✅ R5: solo SoporteTI puede desbloquearReset account lockout counter after30 minutesBuena práctica

13.2 GPO-RestriccionesEmpleados
Vincular a: OU=Empleados
Deshabilitar Panel de Control:
User Configuration → Policies → Administrative Templates → Control Panel
→ "Prohibit access to Control Panel and PC settings" → Enabled
Deshabilitar CMD:
User Configuration → Policies → Administrative Templates → System
→ "Prevent access to the command prompt" → Enabled
→ "Disable the command prompt script processing also" → Yes

13.3 GPO-RestriccionesSoftware
Vincular a: OU=SURCONNECT
Ruta:
User Configuration → Policies → Administrative Templates
  → Windows Components → Windows Installer
ConfiguraciónValorProhibit user installsEnabled → Prohibit User InstallsPrevent removable media source for any installEnabledTurn off Windows InstallerEnabled → For non-managed applications only
Excluir GRP-SoporteTI (Security Filtering):

Seleccionar la GPO → pestaña Delegation → Advanced...
Add → buscar GRP-SoporteTI → OK
Con GRP-SoporteTI seleccionado, en columna Deny marcar: ✅ Apply Group Policy
OK → confirmar advertencia: Yes


13.4 GPO-SeguridadEquipos
Vincular a: OU=EquiposLAN
Computer Configuration → Policies → Windows Settings
  → Security Settings → Local Policies → Security Options
→ "Accounts: Guest account status" → Disabled

14. Fase 8 — Delegación de Control para SoporteTI
La delegación permite a GRP-SoporteTI desbloquear cuentas sin acceso administrativo completo.
Asistente de Delegación de Control (GUI)

En ADUC, clic derecho sobre OU=Usuarios → "Delegate Control..."
Add → buscar GRP-SoporteTI → OK → Next
Seleccionar "Create a custom task to delegate" → Next
Seleccionar "Only the following objects in the folder:" → ✅ User objects → Next
Marcar los permisos:

✅ Reset password
✅ Read lockoutTime
✅ Write lockoutTime


Next → Finish

Verificación
powershell(Get-ACL "AD:\OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net").Access |
    Where-Object { $_.IdentityReference -like "*SoporteTI*" } |
    Select-Object IdentityReference, ActiveDirectoryRights, AccessControlType
Cómo desbloquear cuentas (desde PC-WIN-02 como soporte.tecnico01)
powershellSearch-ADAccount -LockedOut | Select-Object Name, SamAccountName, LockedOut
Unlock-ADAccount -Identity "juan.garcia"
Get-ADUser -Identity "juan.garcia" -Properties LockedOut | Select-Object Name, LockedOut

15. Validación y Comandos de Verificación
Forzar actualización de políticas
powershellgpupdate /force
gpupdate /force /wait:0 /logoff
Ver políticas aplicadas (gpresult)
powershellgpresult /r                                             # resumen en consola
gpresult /h C:\GPO-Report.html /f                       # reporte HTML completo
gpresult /s PC-WIN-01 /user SDMC\juan.garcia /r         # usuario remoto
Comandos PowerShell de AD
powershell# Ver todas las GPOs
Get-GPO -All | Select-Object DisplayName, GpoStatus, CreationTime

# Política de contraseñas efectiva
Get-ADDefaultDomainPasswordPolicy

# Usuarios bloqueados
Search-ADAccount -LockedOut | Select-Object Name, SamAccountName, LockedOut

# Verificar bloqueo de una cuenta
Get-ADUser -Identity "juan.garcia" -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt |
    Select-Object Name, LockedOut, BadLogonCount, LastBadPasswordAttempt

# Membresía de grupos
Get-ADGroupMember -Identity "GRP-SoporteTI" -Recursive | Select-Object Name, SamAccountName
Get-ADPrincipalGroupMembership -Identity "juan.garcia" | Select-Object Name
Tabla de pruebas — Validación de R5
#Política R5Cómo probarlaResultado esperado1Deshabilitar Panel de ControlLogin como juan.garcia → intentar abrir Panel de ControlMensaje de restricción2Deshabilitar CMDComo juan.garcia → Win+R → cmdMensaje de restricción3Restricción de softwareComo juan.garcia → ejecutar instalador .msiError de Windows Installer4Soporte TI instala softwareComo soporte.tecnico01 → ejecutar instaladorInstalación procede normalmente5Cuenta de invitadonet user Guest en PC-WIN-01Account active: No6Longitud mínima contraseñaCambiar contraseña a menos de 10 charsWindows rechaza el cambio7Complejidad contraseñaIntentar contraseña solo minúsculasWindows rechaza por complejidad8Bloqueo tras 3 intentos3 intentos fallidos como juan.garciaCuenta bloqueada en el 4to intento9Solo SoporteTI desbloqueaUnlock-ADAccount desde soporte.tecnico01Desbloqueo exitoso10Usuarios normales no puedenUnlock-ADAccount desde juan.garciaError: acceso denegado

16. Evidencias a Capturar
Instalación y configuración de AD
#EvidenciaQué debe mostrarDónde capturarE-01Rol AD DS instaladoServer Manager con AD DS marcado como instaladoSRV-ADE-02Resumen de promociónPantalla Prerequisites Check sin errores en rojoSRV-ADE-03Login post-promociónPantalla de inicio mostrando SDMC\AdministratorSRV-ADE-04ADUC con estructura OUADUC expandido con toda la estructura OU creadaSRV-ADE-05Usuarios y grupos creadosADUC mostrando los usuarios en sus OUs y los gruposSRV-ADE-06Get-ADDomainSalida PowerShell mostrando sdmc.net configuradoSRV-AD (PowerShell)E-07netdom query fsmoTodos los roles FSMO en SRV-ADSRV-AD
Unión al dominio
#EvidenciaQué debe mostrarE-08Mensaje de bienvenidaPop-up "Welcome to the sdmc.net domain" en PC-WIN-01E-09Propiedades del sistemaPC-WIN-01 mostrando Domain: sdmc.netE-10Login con usuario de dominioPantalla de login mostrando SDMC\juan.garciaE-11PC en ADUCPC-WIN-01 y PC-WIN-02 en OU=EquiposLANE-12Linux unidorealm list mostrando sdmc.net configured: kerberos-member
GPOs — configuración y validación
#EvidenciaQué debe mostrarE-13GPMC - Vista generalLas 4 GPOs vinculadas a sus OUsE-14GPO contraseñasMinimum password length = 10, Complexity = EnabledE-15GPO bloqueoAccount lockout threshold = 3, duration = 0E-16GPO Panel de ControlProhibit access to Control Panel = EnabledE-17GPO CMDPrevent access to command prompt = EnabledE-18GPO softwareTurn off Windows Installer = EnabledE-19GPO cuenta invitadoGuest account status = DisabledE-20Security Filtering SoporteTIGRP-SoporteTI con Deny en Apply Group PolicyE-21Panel de Control bloqueadoMensaje de error como juan.garciaE-22CMD bloqueadoMensaje de error como juan.garciaE-23Software bloqueadoError al ejecutar .msi como juan.garciaE-24Software permitido a soporteInstalador .msi ejecuta como soporte.tecnico01E-25Panel de Control disponible soportePanel de Control abre como soporte.tecnico01E-26gpresult juan.garciaGPO-RestriccionesEmpleados y GPO-RestriccionesSoftware aplicadasE-27gpresult soporte.tecnico01GPO-RestriccionesSoftware con estado "Denied (Security)"E-28Cuenta bloqueada3 intentos fallidos → 4to intento muestra "account locked"E-29Desbloqueo por SoporteTISalida de Unlock-ADAccount + verificaciónE-30Contraseña rechazadaIntento de < 10 chars → Windows rechazaE-31Cuenta invitado deshabilitadanet user Guest mostrando Account active: No

17. Troubleshooting Común
El cliente no puede unirse al dominio
Síntoma: Error "The domain sdmc.net could not be contacted"
powershellipconfig /all | findstr "DNS Servers"   # debe mostrar 172.16.64.2
ping 172.16.64.2
ping SRV-AD.sdmc.net                    # si falla pero el anterior funciona → problema DNS
Test-NetConnection -ComputerName 172.16.64.2 -Port 88   # verificar Kerberos
ipconfig /flushdns
ipconfig /registerdns
Las GPOs no se aplican
Síntoma: El usuario puede abrir el Panel de Control aunque debería estar bloqueado
powershellgpupdate /force
gpresult /r
Get-ADUser -Identity "juan.garcia" -Properties DistinguishedName | Select-Object DistinguishedName
Verificar también:

¿El usuario está en la OU correcta?
¿La GPO está vinculada a la OU correcta?
¿Hay herencia bloqueada en la OU (Block Inheritance)?
¿El Security Filtering incluye Authenticated Users?

La política de contraseñas no aplica
Causa: GPO de contraseñas vinculada a una OU en lugar del dominio raíz.
powershellGet-GPInheritance -Target "DC=sdmc,DC=net"
Get-ADDefaultDomainPasswordPolicy
SoporteTI no puede desbloquear cuentas
powershell(Get-ACL "AD:\OU=Empleados,OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net").Access |
    Where-Object { $_.IdentityReference -like "*SoporteTI*" }
# Si no aparece nada → re-ejecutar el Delegation of Control Wizard
PC-LNX-01 no puede unirse al dominio
bashtimedatectl status
sudo timedatectl set-ntp true
hostnamectl status
nslookup sdmc.net 172.16.64.2
nc -zv 172.16.64.2 88
Error Kerberos KDC_ERR_SKEW (desfase horario)
powershellw32tm /query /status
w32tm /resync /force
w32tm /config /manualpeerlist:"172.16.64.2" /syncfromflags:manual /reliable:YES /update
net stop w32tm && net start w32tm
w32tm /resync /force
w32tm /stripchart /computer:172.16.64.2 /samples:3
CMD bloqueado pero PowerShell no
La política "Prevent access to the command prompt" bloquea cmd.exe pero no powershell.exe. Para bloquear PowerShell adicionalmente:
User Configuration → Policies → Administrative Templates → System
→ "Don't run specified Windows applications" → Enabled
→ Agregar: powershell.exe, powershell_ise.exe

18. Buenas Prácticas

Nombrar todas las GPOs con el prefijo GPO- seguido de una descripción funcional clara.
Nunca modificar la Default Domain Policy para políticas propias del proyecto.
El servidor SRV-AD nunca debe ser un equipo de uso general.
Acceder a SRV-AD solo por RDP desde la zona de Servidores Internos.
La cuenta Administrator del dominio debe tener contraseña >14 caracteres.
Siempre probar las GPOs en una OU de prueba antes de vincularlas en producción.
Documentar cada GPO con una descripción en el campo Comment del editor.

powershell# Respaldar todas las GPOs
Backup-GPO -All -Path "C:\GPO-Backups" -Comment "Backup $(Get-Date -Format 'yyyy-MM-dd')"

# Cuentas inactivas (buena práctica de mantenimiento)
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00
Fine-Grained Password Policies (avanzado)
powershellNew-ADFineGrainedPasswordPolicy -Name "PSO-SoporteTI" `
    -Precedence 10 -MinPasswordLength 14 -PasswordHistoryCount 10 `
    -ComplexityEnabled $true -LockoutThreshold 3 `
    -LockoutDuration "00:00:00" -LockoutObservationWindow "00:30:00"

Add-ADFineGrainedPasswordPolicySubject -Identity "PSO-SoporteTI" -Subjects "GRP-SoporteTI"

19. Conclusión Técnica
La implementación de AD DS en SRV-AD (172.16.64.2) con dominio sdmc.net resuelve completamente el requerimiento R5:
Requerimiento R5Mecanismo implementadoGPO / ConfiguraciónAutenticación centralizadaAD DS con Kerberos v5Instalación AD DS + unión al dominioDeshabilitar Panel de Control (normales)User Config - Administrative TemplatesGPO-RestriccionesEmpleados → OU EmpleadosDeshabilitar CMD (normales)User Config - Administrative TemplatesGPO-RestriccionesEmpleados → OU EmpleadosRestringir instalación de softwareUser Config - Windows InstallerGPO-RestriccionesSoftware → OU SURCONNECTDeshabilitar cuenta de invitadoComputer Config - Security OptionsGPO-SeguridadEquipos → OU EquiposLANContraseña mínima 10 caracteresComputer Config - Password PolicyGPO-PoliticasContrasenas → dominio raízComplejidad de contraseñaComputer Config - Password PolicyGPO-PoliticasContrasenas → dominio raízBloqueo tras 3 intentosComputer Config - Account LockoutGPO-PoliticasContrasenas → dominio raízSolo SoporteTI desbloquea cuentasDelegation of Control + lockout duration = 0Delegación sobre OU Usuarios
El diseño es escalable: la estructura de OUs permite agregar nuevos departamentos, la separación de GPOs por función facilita el mantenimiento y auditoría, y la delegación de control implementa el principio de mínimo privilegio.


Documentado por: Sara Santacruz Corredor
Asignatura: Redes y Comunicación de Datos — 2026-1
Empresa: SurConnect IT Solutions
Servidor: SRV-AD · 172.16.64.2 · Windows Server 2022
Dominio: sdmc.net