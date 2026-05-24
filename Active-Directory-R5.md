# 5.4 Autenticación Centralizada y Políticas de Grupo

**Responsable:** Sara Santacruz Corredor  
**Requerimiento cubierto:** R5 — Autenticación centralizada y políticas de acceso por rol  
**Servidor principal:** SRV-AD — IP 172.16.64.2 — Windows Server 2022 — Zona Servidores Internos  
**Dominio:** sdmc.net  

---

# Tabla de Contenido

1. Objetivo General  
2. Justificación Técnica  
3. Arquitectura Relacionada y Dependencias  
4. Diseño del Active Directory  
5. Requisitos Previos  
6. Fase 1 — Instalación del Rol AD DS  
7. Fase 2 — Promoción a Controlador de Dominio  
8. Fase 3 — Verificación Post-Instalación  
9. Fase 4 — Creación de la Estructura de OUs  
10. Fase 5 — Creación de Grupos y Usuarios  
11. Fase 6 — Unión de Equipos al Dominio  
12. Tabla Maestra de GPOs  
13. Fase 7 — Configuración de GPOs  
14. Fase 8 — Delegación de Control para SoporteTI  
15. Validación y Comandos de Verificación  
16. Evidencias a Capturar  
17. Troubleshooting Común  
18. Buenas Prácticas  
19. Conclusión Técnica  

---

# 1. Objetivo General

Implementar en **SRV-AD (172.16.64.2)** el servicio de **Active Directory Domain Services (AD DS)** para proveer autenticación centralizada con dominio **sdmc.net** a todos los equipos de la zona LAN (**172.16.0.0/18**), y configurar mediante **Directivas de Grupo (GPOs)** las siete políticas de seguridad diferenciadas por rol exigidas en el requerimiento **R5** del enunciado oficial.

---

# 2. Justificación Técnica

Antes de esta implementación, SurConnect IT Solutions carecía de autenticación centralizada: cada equipo gestionaba sus propias credenciales locales. Este modelo presenta múltiples riesgos:

- Inconsistencia de credenciales.
- Imposibilidad de aplicar políticas uniformes.
- Ausencia de control por rol.

## Solución Implementada con AD DS

| Problema | Solución AD DS |
|---|---|
| Credenciales dispersas | Directorio centralizado con autenticación Kerberos v5 |
| Sin políticas uniformes | GPOs vinculadas a OUs |
| Sin diferenciación de roles | Grupos de seguridad |
| Auditoría imposible | Registro centralizado de eventos |

## ¿Por qué Windows Server 2022 y no OpenLDAP?

Se selecciona Windows Server 2022 debido a que los clientes utilizan Windows 11, permitiendo integración nativa con:

- GPOs
- Kerberos
- NTLM
- Active Directory

OpenLDAP requeriría Samba + Winbind para compatibilidad completa con GPOs, aumentando la complejidad innecesariamente.

---

# 3. Arquitectura Relacionada y Dependencias

```text
[ LAN: 172.16.0.0/18 ]                   [ Servidores Internos: 172.16.64.0/24 ]

  PC-WIN-01 (172.16.0.x) ──────────────► SRV-AD (172.16.64.2)
  PC-WIN-02 (172.16.0.x) ──────────────► AD DS + DNS + GPO
  PC-LNX-01 (172.16.0.x) ──────────────► dominio sdmc.net

         │
         ▼

  FW-PFSENSE (172.16.0.1 / 172.16.64.1)
```

## Dependencias

| Dependencia | Responsable | Impacto |
|---|---|---|
| pfSense debe permitir tráfico hacia SRV-AD | Diego (5.3) | Sin esto no funciona el dominio |
| DHCP debe entregar DNS 172.16.64.2 | Infraestructura (5.2) | Falla unión al dominio |
| SRV-FILES debe integrarse al dominio | Camilo (5.5) | Depende de AD operativo |

## Puertos Requeridos

| Puerto | Protocolo | Servicio |
|---|---|---|
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 123 | UDP | NTP |
| 135 | TCP | RPC |
| 389 | TCP/UDP | LDAP |
| 445 | TCP | SMB |
| 636 | TCP | LDAPS |
| 3268 | TCP | Global Catalog |
| 3269 | TCP | Global Catalog SSL |
| 49152–65535 | TCP | RPC dinámico |

> ⚠️ El puerto UDP 123 (NTP) es crítico para Kerberos.

---

# 4. Diseño del Active Directory

## 4.1 Estructura de OUs

```text
sdmc.net
└── SURCONNECT
    ├── Usuarios
    │   ├── Empleados
    │   └── SoporteTI
    ├── Equipos
    │   └── EquiposLAN
    └── Grupos
```

## 4.2 Grupos de Seguridad

| Grupo | Tipo | Descripción |
|---|---|---|
| GRP-EmpleadosGenerales | Seguridad Global | Usuarios estándar |
| GRP-SoporteTI | Seguridad Global | Soporte técnico |

## 4.3 Usuarios de Prueba

| Usuario | Nombre | OU | Grupo |
|---|---|---|---|
| juan.garcia | Juan García | Empleados | GRP-EmpleadosGenerales |
| soporte.tecnico01 | Técnico Soporte | SoporteTI | GRP-SoporteTI |

---

# 5. Requisitos Previos

- Windows Server 2022 instalado en SRV-AD.
- IP estática: `172.16.64.2`.
- Gateway: `172.16.64.1`.
- DNS: `127.0.0.1`.
- Clientes Windows 11 Pro.
- Ubuntu Desktop 22.04.
- pfSense configurado.

## Verificación horaria

```powershell
w32tm /query /status
w32tm /resync /force
```

## Verificación de IP

```powershell
Get-NetIPAddress -InterfaceAlias "Ethernet"
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
```

---

# 6. Fase 1 — Instalación del Rol AD DS

## Instalación por PowerShell

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools -Verbose

Get-WindowsFeature -Name AD-Domain-Services
```

---

# 7. Fase 2 — Promoción a Controlador de Dominio

## Configuración

- Add a new forest
- Root domain name: `sdmc.net`
- Functional level: Windows Server 2016
- DNS Server: habilitado
- Global Catalog: habilitado

## Verificación

```powershell
Get-Service -Name "NTDS"

Get-ADDomain

Get-ADDomainController
```

---

# 8. Fase 3 — Verificación Post-Instalación

## Roles FSMO

```powershell
netdom query fsmo
```

## DNS

```powershell
Get-DnsServerZone
```

## Diagnóstico completo

```powershell
dcdiag /test:connectivity /test:DNS /test:services
```

---

# 9. Fase 4 — Creación de la Estructura de OUs

```powershell
New-ADOrganizationalUnit -Name "SURCONNECT" -Path "DC=sdmc,DC=net"

New-ADOrganizationalUnit -Name "Usuarios" `
-Path "OU=SURCONNECT,DC=sdmc,DC=net"

New-ADOrganizationalUnit -Name "Empleados" `
-Path "OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net"

New-ADOrganizationalUnit -Name "SoporteTI" `
-Path "OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net"

New-ADOrganizationalUnit -Name "Equipos" `
-Path "OU=SURCONNECT,DC=sdmc,DC=net"

New-ADOrganizationalUnit -Name "EquiposLAN" `
-Path "OU=Equipos,OU=SURCONNECT,DC=sdmc,DC=net"

New-ADOrganizationalUnit -Name "Grupos" `
-Path "OU=SURCONNECT,DC=sdmc,DC=net"
```

---

# 10. Fase 5 — Creación de Grupos y Usuarios

## Grupos

```powershell
New-ADGroup -Name "GRP-EmpleadosGenerales" `
-GroupScope Global `
-GroupCategory Security `
-Path "OU=Grupos,OU=SURCONNECT,DC=sdmc,DC=net"

New-ADGroup -Name "GRP-SoporteTI" `
-GroupScope Global `
-GroupCategory Security `
-Path "OU=Grupos,OU=SURCONNECT,DC=sdmc,DC=net"
```

## Usuarios

```powershell
$Password = ConvertTo-SecureString "Sur@Connect2026!" -AsPlainText -Force

New-ADUser -Name "Juan García" `
-SamAccountName "juan.garcia" `
-UserPrincipalName "juan.garcia@sdmc.net" `
-Path "OU=Empleados,OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net" `
-AccountPassword $Password `
-Enabled $true

New-ADUser -Name "Soporte Tecnico01" `
-SamAccountName "soporte.tecnico01" `
-UserPrincipalName "soporte.tecnico01@sdmc.net" `
-Path "OU=SoporteTI,OU=Usuarios,OU=SURCONNECT,DC=sdmc,DC=net" `
-AccountPassword $Password `
-Enabled $true
```

## Agregar a grupos

```powershell
Add-ADGroupMember -Identity "GRP-EmpleadosGenerales" `
-Members "juan.garcia"

Add-ADGroupMember -Identity "GRP-SoporteTI" `
-Members "soporte.tecnico01"
```

---

# 11. Fase 6 — Unión de Equipos al Dominio

## Verificaciones

```cmd
ipconfig /all
ping 172.16.64.2
nslookup sdmc.net 172.16.64.2
```

## Unir Windows 11

```powershell
Add-Computer -DomainName "sdmc.net" `
-Credential (Get-Credential) `
-Restart -Force
```

## Ubuntu 22.04

```bash
sudo apt-get update

sudo apt-get install -y realmd sssd sssd-tools sssd-ad \
adcli krb5-user samba-common packagekit

realm discover sdmc.net

sudo realm join --user=Administrator sdmc.net

realm list
```

---

# 12. Tabla Maestra de GPOs

| # | GPO | Vinculada a | Configuración |
|---|---|---|---|
| 1 | GPO-PoliticasContrasenas | Dominio raíz | Contraseñas y bloqueo |
| 2 | GPO-RestriccionesEmpleados | OU=Empleados | Bloqueo Panel Control y CMD |
| 3 | GPO-RestriccionesSoftware | OU=SURCONNECT | Restricción instalación software |
| 4 | GPO-SeguridadEquipos | OU=EquiposLAN | Deshabilitar cuenta invitado |

---

# 13. Fase 7 — Configuración de GPOs

## GPO-PoliticasContrasenas

| Configuración | Valor |
|---|---|
| Longitud mínima | 10 |
| Complejidad | Enabled |
| Lockout threshold | 3 |
| Lockout duration | 0 |

## GPO-RestriccionesEmpleados

- Bloquear Panel de Control.
- Bloquear CMD.

## GPO-RestriccionesSoftware

- Bloquear instalación de software para usuarios normales.
- Excluir GRP-SoporteTI mediante Security Filtering.

## GPO-SeguridadEquipos

- Deshabilitar cuenta Guest.

---

# 14. Fase 8 — Delegación de Control para SoporteTI

## Permisos delegados

- Reset password
- Read lockoutTime
- Write lockoutTime

## Desbloqueo de cuentas

```powershell
Search-ADAccount -LockedOut

Unlock-ADAccount -Identity "juan.garcia"
```

---

# 15. Validación y Comandos de Verificación

## Actualizar políticas

```powershell
gpupdate /force
```

## Ver políticas aplicadas

```powershell
gpresult /r

gpresult /h C:\GPO-Report.html /f
```

## Política de contraseña efectiva

```powershell
Get-ADDefaultDomainPasswordPolicy
```

---

# 16. Evidencias a Capturar

| Código | Evidencia |
|---|---|
| E-01 | Rol AD DS instalado |
| E-02 | Promoción sin errores |
| E-03 | Login SDMC\Administrator |
| E-04 | OUs creadas |
| E-05 | Usuarios y grupos |
| E-06 | Get-ADDomain |
| E-07 | FSMO |
| E-08 | Welcome to domain |
| E-09 | Dominio configurado |
| E-10 | Login dominio |
| E-11 | Equipos en OU |
| E-12 | Linux unido |

---

# 17. Troubleshooting Común

## Error: Domain could not be contacted

```powershell
ipconfig /all

ping 172.16.64.2

Test-NetConnection -ComputerName 172.16.64.2 -Port 88
```

## GPO no aplica

```powershell
gpupdate /force

gpresult /r
```

## Error KDC_ERR_SKEW

```powershell
w32tm /resync /force
```

---

# 18. Buenas Prácticas

- No modificar la Default Domain Policy.
- Respaldar todas las GPOs.
- Usar principio de mínimo privilegio.
- Acceso RDP solo desde zona interna.
- Documentar todas las GPOs.

## Backup de GPOs

```powershell
Backup-GPO -All -Path "C:\GPO-Backups"
```

---

# 19. Conclusión Técnica

La implementación de **AD DS** en **SRV-AD (172.16.64.2)** con dominio **sdmc.net** cumple completamente el requerimiento **R5**.

| Requerimiento | Implementación |
|---|---|
| Autenticación centralizada | AD DS + Kerberos |
| Deshabilitar Panel de Control | GPO-RestriccionesEmpleados |
| Deshabilitar CMD | GPO-RestriccionesEmpleados |
| Restringir instalación software | GPO-RestriccionesSoftware |
| Deshabilitar cuenta invitado | GPO-SeguridadEquipos |
| Contraseña mínima 10 caracteres | GPO-PoliticasContrasenas |
| Complejidad de contraseña | GPO-PoliticasContrasenas |
| Bloqueo tras 3 intentos | GPO-PoliticasContrasenas |
| Solo SoporteTI desbloquea cuentas | Delegation of Control |

El diseño es escalable, modular y alineado con el principio de mínimo privilegio.

---

**Documentado por:** Sara Santacruz Corredor  
**Asignatura:** Redes y Comunicación de Datos — 2026-1  
**Empresa:** SurConnect IT Solutions  
**Servidor:** SRV-AD · 172.16.64.2 · Windows Server 2022  
**Dominio:** sdmc.net