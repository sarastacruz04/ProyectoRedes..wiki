# Escenario de Falla

Análisis de los posibles escenarios de falla de los componentes críticos del proyecto, con énfasis especial en **SRV-AD** como punto central de autenticación, resolución DNS y aplicación de políticas de grupo.

---

# Falla de SRV-AD (Controlador de Dominio)

## ¿Qué ocurre si SRV-AD falla?

| Componente | Impacto inmediato | Impacto a largo plazo |
|---|---|---|
| Autenticación de usuarios | Los usuarios con sesión activa continúan trabajando gracias al ticket Kerberos cacheado (10 horas por defecto) | Después de expirar el ticket, ningún usuario podrá iniciar sesión con credenciales de dominio |
| GPOs | Las políticas ya aplicadas permanecen activas porque están cacheadas localmente | No se aplicarán nuevas políticas ni actualizaciones |
| DNS | Falla la resolución del dominio sdmc.net si SRV-AD es el único DNS | Los clientes no podrán localizar el dominio |
| Acceso a archivos | Puede fallar el acceso a recursos compartidos basados en grupos AD | Los permisos dependientes de AD dejarán de funcionar |

---

## Síntomas observables

### Error de autenticación

```text
The trust relationship between this workstation and the primary domain failed
```

---

### Error DNS

```text
The domain sdmc.net could not be contacted
```

---

### Error Kerberos

```text
There are currently no logon servers available to service the logon request
```

---

# Procedimiento de Recuperación

## 1. Verificar estado de la VM

Confirmar en VirtualBox que la máquina virtual **SRV-AD** se encuentra encendida.

---

## 2. Verificar servicios críticos

```powershell
Get-Service NTDS, DNS, KDC, Netlogon
```

## Iniciar servicios si están detenidos

```powershell
Start-Service NTDS
Start-Service DNS
Start-Service KDC
Start-Service Netlogon
```

---

## 3. Verificar configuración IP

```powershell
Get-NetIPAddress -InterfaceAlias "Ethernet"
```

### Resultado esperado

```text
IPAddress : 172.16.64.2
```

---

## 4. Ejecutar diagnóstico del dominio

```powershell
dcdiag /test:connectivity /test:DNS /test:services
```

### Resultado esperado

Todos los tests deben aparecer como:

```text
PASSED
```

---

## 5. Forzar actualización en los clientes

```powershell
gpupdate /force

w32tm /resync /force
```

---

# Falla de pfSense (Firewall)

## Impacto sobre Active Directory

Si pfSense falla o pierde las reglas configuradas para Active Directory:

- Los clientes LAN no podrán comunicarse con SRV-AD.
- Los nuevos inicios de sesión fallarán.
- La unión al dominio dejará de funcionar.
- Las sesiones ya autenticadas continuarán temporalmente gracias al ticket Kerberos cacheado.

---

## Puertos mínimos requeridos

| Puerto | Servicio |
|---|---|
| 53 | DNS |
| 88 | Kerberos |
| 123 | NTP |
| 135 | RPC |
| 389 | LDAP |
| 445 | SMB / GPOs |

---

# Falla de Sincronización Horaria

## Síntoma

```text
KDC_ERR_SKEW
The clock skew between the client and the KDC is too great
```

---

## Impacto

Kerberos v5 exige una diferencia máxima de ±5 minutos entre el Controlador de Dominio y los clientes.

En entornos virtualizados como VirtualBox, las máquinas virtuales pausadas o restauradas mediante snapshots suelen perder sincronización horaria.

---

# Procedimiento de Recuperación

## En SRV-AD

```powershell
w32tm /resync /force
```

---

## En cada cliente

```powershell
w32tm /config /manualpeerlist:"172.16.64.2" `
/syncfromflags:manual `
/reliable:YES `
/update

net stop w32tm && net start w32tm

w32tm /resync /force
```

---

# Falla de la Cuenta Administrator

## Síntoma

- La cuenta `Administrator` del dominio está bloqueada.
- La contraseña del administrador fue olvidada.

---

# Recuperación mediante DSRM

## Procedimiento

1. Reiniciar SRV-AD.
2. Presionar `F8` durante el arranque.
3. Seleccionar:

```text
Directory Services Restore Mode
```

4. Iniciar sesión utilizando la contraseña DSRM configurada durante la promoción:

```text
Sur@Connect2026!
```

5. Desbloquear o restablecer la cuenta Administrator.

---

> ⚠️ La contraseña DSRM debe almacenarse de forma segura.  
> Es el único mecanismo de recuperación de emergencia del dominio Active Directory.

---

# Resumen de Impacto por Componente

| Componente que falla | Servicios afectados | Tiempo hasta impacto visible | Recuperación estimada |
|---|---|---|---|
| SRV-AD apagado | Autenticación, DNS, GPOs | Inmediato para nuevos logins | Reiniciar VM: ~5 min |
| pfSense sin reglas AD | Comunicación LAN → AD | Inmediato | Restaurar reglas: ~10 min |
| Sincronización NTP | Kerberos | Cuando el desfase supera 5 min | Resync: ~2 min |
| Servicio DNS detenido | Resolución de nombres | Inmediato | Reiniciar DNS: ~2 min |

---

# Retos y Soluciones — Control de Acceso Perimetral

---

## Reto 1 — SquidGuard no bloquea tráfico HTTPS

### Problema

El tráfico HTTPS viaja cifrado mediante TLS, por lo que SquidGuard no puede inspeccionar directamente el contenido web sin descifrar la conexión.

### Solución implementada

Se utilizó filtrado basado en:

- Dominio
- SNI (Server Name Indication)

SquidGuard identifica el dominio solicitado durante el handshake TLS sin necesidad de SSL Inspection.

### Resultado

- Bloqueo funcional de dominios HTTPS.
- Menor complejidad administrativa.
- Sin necesidad de instalar certificados CA en los clientes.

---

## Reto 2 — Autenticación AD falla con firewall activo

### Problema

Los clientes no podían:

- Unirse al dominio.
- Aplicar GPOs.
- Autenticarse mediante Kerberos.

Esto ocurría porque pfSense bloqueaba puertos críticos de Active Directory.

### Solución implementada

Se verificaron y habilitaron previamente las reglas de firewall necesarias para AD DS:

| Puerto | Servicio |
|---|---|
| 53 | DNS |
| 88 | Kerberos |
| 123 | NTP |
| 135 | RPC |
| 389 | LDAP |
| 445 | SMB |

### Validación

```powershell
gpresult /r
```

### Resultado esperado

Las GPOs deben aparecer correctamente en:

```text
Applied Group Policy Objects
```

---

## Reto 3 — Conflictos de orden en reglas de firewall

### Problema

Algunas reglas más generales en pfSense tenían prioridad sobre reglas específicas, provocando bloqueos inesperados.

### Solución implementada

- Reorganización manual del orden de reglas.
- Uso de herramientas de diagnóstico de pfSense.

### Herramienta utilizada

```text
Diagnostics → Test Rule
```

Permite verificar exactamente qué regla coincide con un paquete específico.

### Resultado

- Tráfico correctamente clasificado.
- Eliminación de conflictos entre reglas.

---

## Reto 4 — NAT Hairpin

### Problema

Los clientes LAN no podían acceder a `sdmc.net` utilizando el nombre DNS interno, porque el tráfico intentaba salir hacia WAN y regresar.

### Solución implementada

Se configuró:

```text
Split-Horizon DNS
```

SRV-AD resuelve:

```text
sdmc.net
```

Directamente hacia la IP privada de la DMZ.

### Resultado

- Los clientes LAN acceden localmente al portal.
- Se evita tráfico innecesario hacia WAN.
- Menor latencia y mayor estabilidad.

---

# Consideraciones Finales

La arquitectura implementada depende principalmente de SRV-AD como:

- Controlador de Dominio
- Servidor DNS
- Servidor Kerberos
- Distribuidor de GPOs

Por esta razón, la disponibilidad de SRV-AD es crítica para toda la infraestructura.

Las pruebas demuestran que:

- Las sesiones autenticadas continúan temporalmente gracias al caché Kerberos.
- Las GPOs permanecen aplicadas localmente incluso ante fallas temporales.
- El mayor punto de riesgo es la pérdida de conectividad entre clientes y SRV-AD.

Como medida futura de alta disponibilidad, se recomienda implementar:

- Un segundo controlador de dominio adicional.
- DNS redundante.
- Sincronización NTP centralizada.
- Respaldos automáticos del estado del sistema (System State Backup).