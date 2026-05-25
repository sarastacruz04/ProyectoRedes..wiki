# 5.5 Servidor de Distribución de Software

**Responsable:** Camilo Andrés Gutiérrez Barriga  
**Requerimiento cubierto:** R6 — Distribución de software autorizado  
**Servidor:** SRV-FILES — IP 172.16.64.3 — Windows Server 2022 — Zona Servidores Internos  
**Protocolo:** SMB (Server Message Block)  
**Grupo autorizado:** GRP-SoporteTI (definido en AD DS por Sara — R5)

---

## 1. Objetivo

Configurar en SRV-FILES (172.16.64.3) un recurso compartido SMB que contenga el repositorio de software autorizado de SurConnect IT Solutions, accesible únicamente por el grupo GRP-SoporteTI del dominio sdmc.net.

---

## 2. Arquitectura

```
[ LAN: 172.16.0.0/18 ]               [ Servidores Internos: 172.16.64.0/24 ]
  PC-WIN-02 (soporte.tecnico01) ────► SRV-FILES (172.16.64.3)
  ACCESO PERMITIDO                    \\SRV-FILES\SoftwareAutorizado

  PC-WIN-01 (juan.garcia) ──────────► SRV-FILES (172.16.64.3)
  ACCESO DENEGADO                     Error: Acceso denegado
```

---

## 3. Dependencias

| Dependencia | Responsable | Detalle |
|---|---|---|
| AD DS operativo en SRV-AD | Sara (R5) | SRV-FILES debe unirse al dominio sdmc.net |
| Grupo GRP-SoporteTI creado | Sara (R5) | El share SMB usa este grupo para permisos |
| Usuario soporte.tecnico01 | Sara (R5) | Usuario de prueba del grupo SoporteTI |
| Usuario juan.garcia | Sara (R5) | Usuario de prueba empleado normal |
| pfSense permite SMB LAN → Internos | Diego (R2) | Puerto TCP 445 habilitado |

---

## 4. Instalador de prueba

Se incluye el instalador **7-Zip 26.01 (7z2601-x64.exe)** como software de prueba en el repositorio para demostrar el funcionamiento durante la sustentación.

---

## 5. Comandos de configuración

### 5.1 Verificar unión al dominio

```powershell
(Get-WmiObject Win32_ComputerSystem).Domain
# Debe responder: sdmc.net
```

Si no está unido ejecutar:

```powershell
Add-Computer -DomainName "sdmc.net" `
  -Credential (Get-Credential) `
  -Restart -Force
```

Credenciales cuando las pida:  
Usuario: Administrator  
Contraseña: Sur@Connect2026!  
La VM se reinicia sola, esperar que vuelva.

### 5.2 Crear carpeta del repositorio

```powershell
New-Item -Path "C:\SoftwareAutorizado" -ItemType Directory
New-Item -Path "C:\SoftwareAutorizado\Instaladores" -ItemType Directory
```

### 5.3 Copiar el instalador de prueba

Copiar el archivo 7z2601-x64.exe dentro de:  
C:\SoftwareAutorizado\Instaladores\

### 5.4 Crear el recurso compartido SMB

```powershell
New-SmbShare -Name "SoftwareAutorizado" `
  -Path "C:\SoftwareAutorizado" `
  -Description "Repositorio de software autorizado - Solo Soporte TI" `
  -FullAccess "SDMC\GRP-SoporteTI" `
  -NoAccess "Everyone"
```

### 5.5 Configurar permisos NTFS

```powershell
$acl = Get-Acl "C:\SoftwareAutorizado"
$acl.SetAccessRuleProtection($true, $false)

$rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
  "SDMC\GRP-SoporteTI",
  "FullControl",
  "ContainerInherit,ObjectInherit",
  "None",
  "Allow"
)
$acl.AddAccessRule($rule)

$ruleAdmin = New-Object System.Security.AccessControl.FileSystemAccessRule(
  "SDMC\Domain Admins",
  "FullControl",
  "ContainerInherit,ObjectInherit",
  "None",
  "Allow"
)
$acl.AddAccessRule($ruleAdmin)

Set-Acl "C:\SoftwareAutorizado" $acl
```

### 5.6 Verificar permisos del share

```powershell
Get-SmbShareAccess -Name "SoftwareAutorizado"
# Debe mostrar:
# GRP-SoporteTI → Full
# Everyone      → No Access
```

---

## 6. Validación

| Prueba | Usuario | Desde | Resultado esperado |
|---|---|---|---|
| Acceso al share | soporte.tecnico01 | PC-WIN-02 | Ve la carpeta y el instalador |
| Acceso al share | juan.garcia | PC-WIN-01 | Error: Acceso denegado |

Ruta de acceso desde los clientes:

```
\\172.16.64.3\SoftwareAutorizado
```

---

## 7. Evidencias a capturar

| Código | Evidencia |
|---|---|
| E-S01 | SRV-FILES unido al dominio — (Get-WmiObject Win32_ComputerSystem).Domain |
| E-S02 | Get-SmbShareAccess mostrando GRP-SoporteTI Full y Everyone No Access |
| E-S03 | soporte.tecnico01 accede al share desde PC-WIN-02 y ve el instalador |
| E-S04 | juan.garcia recibe acceso denegado desde PC-WIN-01 |

---

## 8. Preguntas guía respondidas

**¿Cómo se restringe el acceso a un recurso SMB a un grupo específico del directorio?**  
Se combina el control de acceso SMB con permisos NTFS. A nivel SMB se asigna FullAccess únicamente al grupo GRP-SoporteTI y NoAccess a Everyone. A nivel NTFS se configura la ACL de la carpeta para que solo GRP-SoporteTI y Domain Admins tengan control total, eliminando la herencia de permisos. Esta doble capa garantiza que aunque alguien intente acceder por otro método, los permisos del sistema de archivos lo bloqueen.

**¿Dónde debe ubicarse este servidor: en la zona de servidores internos o en la DMZ?**  
En la zona de Servidores Internos (172.16.64.0/24). El repositorio de software es un recurso interno que solo deben usar los analistas de soporte técnico desde la LAN. Ubicarlo en la DMZ lo expondría innecesariamente a accesos desde Internet, violando el principio de mínimo privilegio.

---

**Documentado por:** Camilo Andrés Gutiérrez Barriga  
**Asignatura:** Redes y Comunicación de Datos — 2026-1  
**Empresa:** SurConnect IT Solutions  
**Servidor:** SRV-FILES · 172.16.64.3 · Windows Server 2022  
**Dominio:** sdmc.net
