<html>
<body>
<!--StartFragment--><h1 data-section-id="t23gbv" data-start="0" data-end="53">5.4 Autenticación Centralizada y Políticas de Grupo</h1>
<p data-start="55" data-end="312"><strong data-start="55" data-end="71">Responsable:</strong> Sara Santacruz Corredor<br data-start="95" data-end="98">
<strong data-start="98" data-end="125">Requerimiento cubierto:</strong> R5 — Autenticación centralizada y políticas de acceso por rol<br data-start="187" data-end="190">
<strong data-start="190" data-end="213">Servidor principal:</strong> SRV-AD — IP 172.16.64.2 — Windows Server 2022 — Zona Servidores Internos<br data-start="286" data-end="289">
<strong data-start="289" data-end="301">Dominio:</strong> sdmc.net</p>
<hr data-start="314" data-end="317">
<h1 data-section-id="1bl52zm" data-start="319" data-end="339">Tabla de Contenido</h1>
<ol data-start="341" data-end="1024">
<li data-section-id="1sewa2y" data-start="341" data-end="362">
Objetivo General
</li>
<li data-section-id="19g9nwp" data-start="363" data-end="389">
Justificación Técnica
</li>
<li data-section-id="1e8qgcn" data-start="390" data-end="434">
Arquitectura Relacionada y Dependencias
</li>
<li data-section-id="1qgygdu" data-start="435" data-end="467">
Diseño del Active Directory
</li>
<li data-section-id="1xmulf6" data-start="468" data-end="491">
Requisitos Previos
</li>
<li data-section-id="s8uayk" data-start="492" data-end="531">
Fase 1 — Instalación del Rol AD DS
</li>
<li data-section-id="1exijwr" data-start="532" data-end="580">
Fase 2 — Promoción a Controlador de Dominio
</li>
<li data-section-id="12p4um1" data-start="581" data-end="624">
Fase 3 — Verificación Post-Instalación
</li>
<li data-section-id="cd5cdt" data-start="625" data-end="671">
Fase 4 — Creación de la Estructura de OUs
</li>
<li data-section-id="118v2x" data-start="672" data-end="716">
Fase 5 — Creación de Grupos y Usuarios
</li>
<li data-section-id="43zorc" data-start="717" data-end="759">
Fase 6 — Unión de Equipos al Dominio
</li>
<li data-section-id="u1upet" data-start="760" data-end="787">
Tabla Maestra de GPOs
</li>
<li data-section-id="4anmui" data-start="788" data-end="824">
Fase 7 — Configuración de GPOs
</li>
<li data-section-id="ixidxv" data-start="825" data-end="876">
Fase 8 — Delegación de Control para SoporteTI
</li>
<li data-section-id="1f42hqr" data-start="877" data-end="920">
Validación y Comandos de Verificación
</li>
<li data-section-id="16fx34i" data-start="921" data-end="948">
Evidencias a Capturar
</li>
<li data-section-id="e35rc0" data-start="949" data-end="976">
Troubleshooting Común
</li>
<li data-section-id="1mlno74" data-start="977" data-end="999">
Buenas Prácticas
</li>
<li data-section-id="129q51j" data-start="1000" data-end="1024">
Conclusión Técnica
</li>
</ol>
<hr data-start="1026" data-end="1029">
<h1 data-section-id="1cyvw09" data-start="1031" data-end="1052">1. Objetivo General</h1>
<p data-start="1054" data-end="1441">Implementar en <strong data-start="1069" data-end="1093">SRV-AD (172.16.64.2)</strong> el servicio de <strong data-start="1109" data-end="1153">Active Directory Domain Services (AD DS)</strong> para proveer autenticación centralizada con dominio <strong data-start="1206" data-end="1218">sdmc.net</strong> a todos los equipos de la zona LAN (<strong data-start="1255" data-end="1272">172.16.0.0/18</strong>), y configurar mediante <strong data-start="1297" data-end="1327">Directivas de Grupo (GPOs)</strong> las siete políticas de seguridad diferenciadas por rol exigidas en el requerimiento <strong data-start="1412" data-end="1418">R5</strong> del enunciado oficial.</p>
<hr data-start="1443" data-end="1446">
<h1 data-section-id="96suju" data-start="1448" data-end="1474">2. Justificación Técnica</h1>
<p data-start="1476" data-end="1665">Antes de esta implementación, SurConnect IT Solutions carecía de autenticación centralizada: cada equipo gestionaba sus propias credenciales locales. Este modelo presenta múltiples riesgos:</p>
<ul data-start="1667" data-end="1779">
<li data-section-id="1wpuub9" data-start="1667" data-end="1700">
Inconsistencia de credenciales.
</li>
<li data-section-id="18kfstp" data-start="1701" data-end="1748">
Imposibilidad de aplicar políticas uniformes.
</li>
<li data-section-id="107z1iz" data-start="1749" data-end="1779">
Ausencia de control por rol.
</li>
</ul>
<h2 data-section-id="35ahos" data-start="1781" data-end="1815">Solución Implementada con AD DS</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Problema | Solución AD DS
-- | --
Credenciales dispersas | Directorio centralizado con autenticación Kerberos v5
Sin políticas uniformes | GPOs vinculadas a OUs
Sin diferenciación de roles | Grupos de seguridad
Auditoría imposible | Registro centralizado de eventos

</div></div>
<p data-start="10834" data-end="10915">El diseño es escalable, modular y alineado con el principio de mínimo privilegio.</p>
<hr data-start="10917" data-end="10920">
<p data-start="10922" data-end="11145" data-is-last-node="" data-is-only-node=""><strong data-start="10922" data-end="10942">Documentado por:</strong> Sara Santacruz Corredor<br data-start="10966" data-end="10969">
<strong data-start="10969" data-end="10984">Asignatura:</strong> Redes y Comunicación de Datos — 2026-1<br data-start="11023" data-end="11026">
<strong data-start="11026" data-end="11038">Empresa:</strong> SurConnect IT Solutions<br data-start="11062" data-end="11065">
<strong data-start="11065" data-end="11078">Servidor:</strong> SRV-AD · 172.16.64.2 · Windows Server 2022<br data-start="11121" data-end="11124">
<strong data-start="11124" data-end="11136">Dominio:</strong> sdmc.net</p><!--EndFragment-->
</body>
</html>