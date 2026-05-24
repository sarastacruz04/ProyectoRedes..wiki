# Exportación y Respaldo de Configuraciones

**Responsable:** Sara Santacruz Corredor  
**Servidor:** SRV-AD — 172.16.64.2 — Windows Server 2022  
**Dominio:** sdmc.net

---

# 1. Respaldo de GPOs

Las Directivas de Grupo (GPOs) son uno de los componentes más críticos de Active Directory Domain Services.  
El respaldo periódico permite recuperar configuraciones ante:

- Eliminación accidental.
- Corrupción de SYSVOL.
- Cambios incorrectos en políticas de seguridad.
- Fallos del controlador de dominio.

---

## Respaldar todas las GPOs

```powershell
# Crear carpeta de respaldo con fecha

$fecha = Get-Date -Format "yyyy-MM-dd"

$ruta = "C:\Respaldos\GPO-$fecha"

New-Item -ItemType Directory -Path $ruta -Force

# Respaldar todas las GPOs del dominio

Backup-GPO -All `
-Path $ruta `
-Comment "Respaldo automatico $fecha"
```

---

## Respaldar GPOs específicas

```powershell
Backup-GPO -Name "GPO-PoliticasContrasenas" `
-Path $ruta

Backup-GPO -Name "GPO-RestriccionesEmpleados" `
-Path $ruta

Backup-GPO -Name "GPO-RestriccionesSoftware" `
-Path $ruta

Backup-GPO -Name "GPO-SeguridadEquipos" `
-Path $ruta
```

---

## Listar respaldos existentes

```powershell
Get-GPOBackup -All -Path $ruta |
Select-Object DisplayName, BackupId, Timestamp
```

---

# 2. Restaurar GPOs desde Respaldo

La restauración permite recuperar configuraciones eliminadas o revertir cambios no deseados.

---

## Restaurar una GPO específica

```powershell
Restore-GPO `
-Name "GPO-PoliticasContrasenas" `
-Path $ruta
```

---

## Restaurar desde un BackupId específico

```powershell
$backup = Get-GPOBackup -All -Path $ruta |
Where-Object {
    $_.DisplayName -eq "GPO-PoliticasContrasenas"
} |
Select-Object -Last 1

Restore-GPO `
-BackupId $backup.BackupId `
-Path $ruta `
-TargetName "GPO-PoliticasContrasenas"
```

---

# 3. Exportar Estructura de Active Directory

La exportación de objetos AD facilita:

- Auditoría.
- Documentación.
- Migraciones.
- Recuperación parcial de configuraciones.

---

# Exportar OUs

```powershell
Get-ADOrganizationalUnit `
-Filter * `
-SearchBase "OU=SURCONNECT,DC=sdmc,DC=net" |

Select-Object Name, DistinguishedName |

Export-Csv `
-Path "C:\Respaldos\OUs-$fecha.csv" `
-NoTypeInformation `
-Encoding UTF8
```

---

# Exportar Usuarios

```powershell
Get-ADUser `
-Filter * `
-SearchBase "OU=SURCONNECT,DC=sdmc,DC=net" `
-Properties SamAccountName,
            UserPrincipalName,
            DistinguishedName,
            Enabled,
            LastLogonDate |

Select-Object Name,
              SamAccountName,
              UserPrincipalName,
              DistinguishedName,
              Enabled |

Export-Csv `
-Path "C:\Respaldos\Usuarios-$fecha.csv" `
-NoTypeInformation `
-Encoding UTF8
```

---

# Exportar Grupos y Membresías

```powershell
Get-ADGroup `
-Filter * `
-SearchBase "OU=Grupos,OU=SURCONNECT,DC=sdmc,DC=net" |

ForEach-Object {

    $grupo = $_.Name

    Get-ADGroupMember -Identity $_ |

    ForEach-Object {

        [PSCustomObject]@{
            Grupo   = $grupo
            Miembro = $_.SamAccountName
            Tipo    = $_.objectClass
        }

    }

} |

Export-Csv `
-Path "C:\Respaldos\Grupos-$fecha.csv" `
-NoTypeInformation `
-Encoding UTF8
```

---

# 4. Exportar Política de Contraseñas Efectiva

```powershell
Get-ADDefaultDomainPasswordPolicy |

Select-Object MinPasswordLength,
              PasswordHistoryCount,
              MaxPasswordAge,
              ComplexityEnabled,
              LockoutThreshold,
              LockoutDuration |

Export-Csv `
-Path "C:\Respaldos\PoliticaContrasenas-$fecha.csv" `
-NoTypeInformation
```

---

# 5. Generar Reportes HTML de GPOs

Los reportes HTML permiten visualizar gráficamente:

- Configuración de políticas.
- Configuración Computer/User.
- Security Filtering.
- Delegaciones.
- Estado de las GPOs.

---

## Generar reporte HTML de cada GPO

```powershell
foreach ($gpo in @(
    "GPO-PoliticasContrasenas",
    "GPO-RestriccionesEmpleados",
    "GPO-RestriccionesSoftware",
    "GPO-SeguridadEquipos"
)) {

    Get-GPOReport `
    -Name $gpo `
    -ReportType HTML `
    -Path "C:\Respaldos\$gpo-$fecha.html"

}
```

---

# 6. Estado del Sistema AD DS

La validación periódica del estado del dominio permite detectar:

- Problemas DNS.
- Servicios detenidos.
- Errores de replicación.
- Problemas en FSMO.
- Fallas de autenticación.

---

# Diagnóstico completo del dominio

```powershell
dcdiag `
/test:connectivity `
/test:DNS `
/test:services `
/test:replications
```

---

# Verificar roles FSMO

```powershell
netdom query fsmo
```

---

# Verificar servicios críticos de AD DS

```powershell
Get-Service NTDS,
            DNS,
            KDC,
            Netlogon |

Select-Object Name,
              Status,
              StartType
```

---

# Estructura Recomendada de Respaldos

| Tipo de respaldo | Ubicación sugerida |
|---|---|
| GPOs | Carpeta compartida segura |
| Exportaciones CSV | Repositorio central |
| Reportes HTML | Carpeta documental |
| System State Backup | Disco externo o NAS |
| Scripts PowerShell | Repositorio Git privado |

---

# Buenas Prácticas de Respaldo

- Realizar respaldos automáticos semanales.
- Mantener al menos 3 versiones históricas.
- Verificar periódicamente la restauración.
- No almacenar respaldos únicamente en SRV-AD.
- Usar almacenamiento externo o redundante.
- Restringir permisos de acceso a la carpeta de respaldos.

---

# Recomendación de Automatización

Se recomienda programar una tarea automática mediante:

```text
Task Scheduler
```

Para ejecutar diariamente:

```powershell
Backup-GPO -All
```

Y exportaciones de:

- Usuarios.
- OUs.
- Grupos.
- Políticas de contraseñas.

---

# Nota Crítica

> ⚠️ Los respaldos nunca deben almacenarse exclusivamente en SRV-AD.  
> En caso de fallo total del servidor, los respaldos locales se perderían junto con el sistema.

Se recomienda utilizar:

- Carpeta compartida de red.
- NAS.
- Disco externo.
- Repositorio centralizado de respaldos.
- Almacenamiento offline periódico.

---

# Conclusión Técnica

La exportación y respaldo periódico de configuraciones garantiza:

- Recuperación rápida ante fallos.
- Continuidad operativa.
- Recuperación de políticas críticas.
- Auditoría y trazabilidad.
- Protección frente a errores administrativos.

La estrategia implementada cubre:

- GPOs.
- Usuarios.
- OUs.
- Grupos.
- Políticas de seguridad.
- Estado operativo de Active Directory.

Esto asegura la resiliencia administrativa del dominio:

```text
sdmc.net
```

y reduce significativamente el tiempo de recuperación ante incidentes.