# Uso de Inteligencia Artificial

Documentación del uso de herramientas de Inteligencia Artificial durante el desarrollo del proyecto, conforme a las políticas académicas de la asignatura.

---

# Herramientas Utilizadas

| Herramienta | Uso principal |
|---|---|
| Claude (Anthropic) | Generación y revisión de documentación técnica, estructura de comandos PowerShell y redacción de secciones del wiki |
| ChatGPT (OpenAI) | Consultas puntuales sobre configuración de AD DS, troubleshooting y validación de comandos |

---

# Alcance del Uso de IA

---

# Lo que se utilizó IA para hacer

## Estructuración de documentación

La IA se utilizó para:

- Organizar las fases de implementación.
- Estructurar procedimientos técnicos.
- Mejorar la secuencia lógica de instalación y configuración.
- Dar formato técnico consistente al wiki del proyecto.

---

## Revisión de comandos PowerShell

Las herramientas de IA ayudaron a:

- Verificar sintaxis de cmdlets.
- Revisar parámetros de comandos.
- Validar estructura de scripts.

### Ejemplos revisados

```powershell
New-ADUser
Add-ADGroupMember
Backup-GPO
Get-GPOReport
Unlock-ADAccount
```

---

## Redacción técnica

La IA se utilizó para:

- Mejorar claridad técnica.
- Corregir redacción.
- Estandarizar terminología.
- Organizar explicaciones complejas de Active Directory y GPOs.

---

## Generación de tablas

Las herramientas de IA facilitaron la creación de tablas para:

- Puertos requeridos.
- GPOs.
- Evidencias.
- Validaciones.
- Escenarios de falla.
- Checklist de pruebas.

---

## Troubleshooting

La IA apoyó la identificación de:

- Errores comunes.
- Causas probables.
- Procedimientos de recuperación.

### Ejemplos

| Error | Apoyo recibido |
|---|---|
| `KDC_ERR_SKEW` | Diagnóstico de desfase horario Kerberos |
| GPOs no aplicadas | Revisión de herencia y Security Filtering |
| Errores de unión al dominio | Validación DNS y puertos AD |
| Problemas de autenticación | Verificación de sincronización NTP |

---

# Lo que NO se delegó a IA

---

# Diseño de arquitectura

Las siguientes decisiones fueron tomadas directamente por el equipo:

- Diseño de la estructura de OUs.
- Separación de grupos de seguridad.
- Diseño de GPOs.
- Segmentación lógica de red.
- Integración con pfSense.
- Decisión de usar Windows Server 2022 sobre OpenLDAP.

Estas decisiones se justificaron técnicamente con base en los requerimientos oficiales del proyecto.

---

# Implementación real

Todos los procedimientos fueron ejecutados manualmente por el equipo en el entorno de laboratorio.

### Incluyendo

- Instalación de AD DS.
- Promoción del controlador de dominio.
- Creación de usuarios y grupos.
- Aplicación de GPOs.
- Unión de equipos Windows y Linux al dominio.
- Configuración de firewall y conectividad.

---

# Evidencias

Las evidencias incluidas en el proyecto corresponden a:

- Capturas reales.
- Consolas reales.
- Resultados obtenidos en VirtualBox.

No se utilizaron imágenes generadas por IA.

---

# Análisis de requerimientos

El análisis del enunciado del proyecto fue realizado directamente por el equipo.

Incluyendo:

- Interpretación del requerimiento R5.
- Definición de controles de seguridad.
- Relación entre requerimientos y soluciones técnicas.
- Diseño lógico de autenticación centralizada.

---

# Reflexión sobre el Uso Responsable de IA

El uso de Inteligencia Artificial en este proyecto se manejó como una herramienta de apoyo técnico y documental, no como un reemplazo del aprendizaje práctico ni del criterio profesional.

Cada recomendación generada por IA fue:

- Revisada manualmente.
- Validada técnicamente.
- Probada en el entorno real.
- Adaptada al contexto específico de SurConnect IT Solutions.

---

# Validación Real de Configuraciones

Durante la implementación se presentaron problemas reales que requirieron análisis y resolución directa por parte del equipo.

## Ejemplos

| Problema | Resolución realizada |
|---|---|
| Desfase horario Kerberos | Resincronización NTP manual |
| GPOs no aplicadas | Corrección de OU y Security Filtering |
| Problemas DNS | Reconfiguración de SRV-AD como DNS principal |
| Delegación incorrecta | Reconfiguración del Delegation of Control Wizard |
| Problemas de autenticación | Validación de puertos AD en pfSense |

---

# Consideraciones Éticas y Académicas

El uso de IA se realizó respetando:

- Las políticas académicas de la asignatura.
- La validación práctica de configuraciones.
- La comprensión técnica de cada componente implementado.

La IA fue utilizada como:

- Asistente técnico.
- Herramienta de consulta.
- Apoyo documental.

Pero no reemplazó:

- La implementación práctica.
- El análisis crítico.
- La validación funcional.
- La toma de decisiones técnicas.

---

# Conclusión

Las herramientas de Inteligencia Artificial aportaron apoyo significativo en:

- Organización documental.
- Claridad técnica.
- Validación de sintaxis.
- Troubleshooting inicial.

Sin embargo, la implementación, validación y resolución final de problemas fue realizada directamente por el equipo en el entorno real del proyecto.

El uso responsable de IA permitió mejorar:

- La calidad de la documentación.
- La consistencia técnica.
- La velocidad de redacción.

Manteniendo al mismo tiempo:

- La comprensión del funcionamiento de Active Directory.
- El aprendizaje práctico.
- La integridad académica del proyecto.

---

**Integrante responsable de esta sección:** Sara Santacruz Corredor