# Validación y Pruebas

Esta sección documenta las pruebas de funcionamiento end-to-end de todos los servicios implementados, incluyendo la validación completa del requerimiento **R5 — Autenticación Centralizada y Políticas de Grupo**.

---

# R5 — Active Directory y GPOs

---

# Prueba 1: Autenticación Centralizada

| Acción | Equipo | Usuario | Resultado esperado |
|---|---|---|---|
| Iniciar sesión con usuario de dominio | PC-WIN-01 | SDMC\juan.garcia | Login exitoso y creación del perfil de dominio |
| Iniciar sesión con usuario de dominio | PC-WIN-02 | SDMC\soporte.tecnico01 | Login exitoso |
| Iniciar sesión desde Linux | PC-LNX-01 | juan.garcia@sdmc.net | Login exitoso mediante SSSD |
| Intentar login con contraseña incorrecta 3 veces | PC-WIN-01 | SDMC\juan.garcia | Cuenta bloqueada en el 4to intento |

---

# Prueba 2: Restricciones para Empleados Normales

## Validación de restricciones

```cmd
# En PC-WIN-01 como SDMC\juan.garcia:

control
# Resultado esperado:
# Error de restricción por GPO

cmd
# Resultado esperado:
# Error de restricción por GPO

msiexec
# Resultado esperado:
# Error de Windows Installer
```

## Verificación de GPOs aplicadas

```powershell
gpresult /r /scope user
```

### Resultado esperado

Debe aparecer en:

```text
Applied Group Policy Objects
```

Las siguientes GPOs:

```text
GPO-RestriccionesEmpleados
GPO-RestriccionesSoftware
```

---

# Prueba 3: SoporteTI sin Restricciones

## Validación de exclusión por Security Filtering

```powershell
# En PC-WIN-02 como SDMC\soporte.tecnico01:

gpresult /r /scope user
```

### Resultado esperado

La GPO:

```text
GPO-RestriccionesSoftware
```

Debe aparecer en:

```text
Denied GPOs
```

Con la razón:

```text
Security (the user is explicitly denied)
```

## Validaciones funcionales

| Acción | Resultado esperado |
|---|---|
| Abrir Panel de Control | Acceso permitido |
| Abrir CMD | Acceso permitido |
| Ejecutar instalador .msi | Instalación permitida |

---

# Prueba 4: Política de Contraseñas

## Validación de longitud mínima y complejidad

```powershell
Set-ADAccountPassword -Identity "juan.garcia" `
-NewPassword (ConvertTo-SecureString "abc123" -AsPlainText -Force)
```

## Resultado esperado

```text
The password does not meet the password policy requirements
```

La contraseña debe ser rechazada debido a:

- Menos de 10 caracteres.
- Falta de complejidad.

---

# Prueba 5: Desbloqueo de Cuentas

## Desbloqueo exitoso por SoporteTI

```powershell
# Ejecutar como soporte.tecnico01

Search-ADAccount -LockedOut

Unlock-ADAccount -Identity "juan.garcia"
```

## Resultado esperado

```text
Cuenta desbloqueada exitosamente
```

---

## Validación de permisos insuficientes

```powershell
# Ejecutar como juan.garcia

Unlock-ADAccount -Identity "juan.garcia"
```

## Resultado esperado

```text
Access is denied
```

---

# Prueba 6: Cuenta de Invitado Deshabilitada

```cmd
# En PC-WIN-01 o PC-WIN-02

net user Guest
```

## Resultado esperado

```text
Account active               No
```

---

# Verificación de Conectividad General

## Validación de puertos requeridos para Active Directory

```powershell
# Desde cualquier equipo de la LAN

Test-NetConnection -ComputerName 172.16.64.2 -Port 88
# Kerberos

Test-NetConnection -ComputerName 172.16.64.2 -Port 389
# LDAP

Test-NetConnection -ComputerName 172.16.64.2 -Port 445
# SMB / GPOs

Test-NetConnection -ComputerName 172.16.64.2 -Port 53
# DNS
```

## Resultado esperado

Todos los puertos deben responder con:

```text
TcpTestSucceeded : True
```

---

# Checklist de Validación R5

## Infraestructura General

- [x] SRV-AD responde en 172.16.64.2 con AD DS activo
- [x] `dcdiag` muestra todos los tests en PASSED
- [x] PC-WIN-01 unido al dominio sdmc.net
- [x] PC-WIN-02 unido al dominio sdmc.net
- [x] PC-LNX-01 unido al dominio (`realm list → configured: kerberos-member`)

---

## Autenticación Centralizada

- [x] juan.garcia puede iniciar sesión en PC-WIN-01
- [x] soporte.tecnico01 puede iniciar sesión en PC-WIN-02
- [x] Login Linux funcional mediante SSSD

---

## Validación de GPOs Restrictivas

- [x] Panel de Control bloqueado para juan.garcia
- [x] CMD bloqueado para juan.garcia
- [x] Instalación de software bloqueada para juan.garcia

---

## Validación de Excepciones para SoporteTI

- [x] Panel de Control accesible para soporte.tecnico01
- [x] CMD accesible para soporte.tecnico01
- [x] Instalación de software permitida para soporte.tecnico01

---

## Políticas de Seguridad

- [x] Cuenta se bloquea tras 3 intentos fallidos
- [x] soporte.tecnico01 puede desbloquear cuentas
- [x] juan.garcia NO puede desbloquear cuentas
- [x] Contraseña menor a 10 caracteres es rechazada
- [x] Contraseña sin complejidad es rechazada
- [x] Cuenta Guest deshabilitada en PC-WIN-01 y PC-WIN-02

---

# Conclusión de Validación

Las pruebas realizadas validan exitosamente el funcionamiento integral de:

- Active Directory Domain Services (AD DS)
- DNS integrado con Active Directory
- Kerberos v5
- Directivas de Grupo (GPOs)
- Delegación de control
- Políticas de seguridad
- Integración multiplataforma Windows/Linux

El requerimiento **R5 — Autenticación Centralizada y Políticas de Grupo** queda completamente validado tanto a nivel funcional como administrativo.