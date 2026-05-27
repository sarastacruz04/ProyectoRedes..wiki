<html>
<body>
<!--StartFragment--><h1 data-section-id="triykc" data-start="0" data-end="62">5.2 Entorno de Implementación — Hipervisor y Redes Virtuales</h1>
<p data-start="64" data-end="251"><strong data-start="64" data-end="80">Responsable:</strong> Maikol Smit Gutiérrez Bello<br data-start="108" data-end="111">
<strong data-start="111" data-end="138">Requerimiento cubierto:</strong> Infraestructura base del entorno virtualizado<br data-start="184" data-end="187">
<strong data-start="187" data-end="202">Hipervisor:</strong> VMware Workstation Pro<br data-start="225" data-end="228">
<strong data-start="228" data-end="240">Dominio:</strong> <code data-start="241" data-end="251">sdmc.net</code></p>
<hr data-start="253" data-end="256">
<h1 data-section-id="1bl52zm" data-start="258" data-end="278">Tabla de Contenido</h1>
<ol data-start="280" data-end="720">
<li data-section-id="1sewa2y" data-start="280" data-end="301">
Objetivo General
</li>
<li data-section-id="1rgnju0" data-start="302" data-end="335">
Justificación del Hipervisor
</li>
<li data-section-id="1frqbao" data-start="336" data-end="378">
Arquitectura del Entorno Virtualizado
</li>
<li data-section-id="1s2vx2h" data-start="379" data-end="409">
Diseño de Redes Virtuales
</li>
<li data-section-id="6tsc7e" data-start="410" data-end="461">
Fase 1 — Creación de Redes Virtuales en VMware
</li>
<li data-section-id="u8ytmc" data-start="462" data-end="501">
Fase 2 — Instalación de FW-PFSENSE
</li>
<li data-section-id="jqw0jo" data-start="502" data-end="541">
Fase 3 — Instalación de Servidores
</li>
<li data-section-id="v3t39c" data-start="542" data-end="586">
Fase 4 — Instalación de Equipos Cliente
</li>
<li data-section-id="xjzrc6" data-start="587" data-end="620">
Verificación de Conectividad
</li>
<li data-section-id="1gawjec" data-start="621" data-end="664">
Especificaciones de Hardware Asignado
</li>
<li data-section-id="1saoid1" data-start="665" data-end="692">
Evidencias a Capturar
</li>
<li data-section-id="1tz6gud" data-start="693" data-end="720">
Troubleshooting Común
</li>
</ol>
<hr data-start="722" data-end="725">
<h1 data-section-id="1cyvw09" data-start="727" data-end="748">1. Objetivo General</h1>
<p data-start="750" data-end="1132">Desplegar en VMware Workstation Pro el entorno virtualizado completo de <strong data-start="822" data-end="849">SurConnect IT Solutions</strong>, compuesto por cuatro zonas de red aisladas (<strong data-start="895" data-end="934">WAN, LAN, Servidores Internos y DMZ</strong>) interconectadas exclusivamente a través del firewall <strong data-start="989" data-end="1003">FW-PFSENSE</strong>, y levantar todas las máquinas virtuales necesarias para que el resto del equipo pueda ejecutar sus configuraciones de servicio.</p>
<hr data-start="1134" data-end="1137">
<h1 data-section-id="cssanf" data-start="1139" data-end="1172">2. Justificación del Hipervisor</h1>
<p data-start="1174" data-end="1299">Se selecciona <strong data-start="1188" data-end="1214">VMware Workstation Pro</strong> como hipervisor de tipo 2 para el entorno de laboratorio por las siguientes razones:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Criterio | Justificación
-- | --
Redes virtuales aisladas | VMware permite crear hasta 10 redes virtuales internas (VMnet) sin adaptador físico, replicando exactamente la segmentación requerida
Múltiples adaptadores por VM | pfSense necesita 4 interfaces simultáneas (WAN, LAN, OPT1, OPT2)
Modo de red Host-only | Permite redes completamente aisladas entre VMs
Snapshots | Permiten revertir configuraciones si ocurre una falla
Compatibilidad con ISOs | Compatible con pfSense, Windows Server 2022 y Ubuntu

</div></div>
<hr data-start="8970" data-end="8973">
<h1 data-section-id="kx28na" data-start="8975" data-end="9002">12. Troubleshooting Común</h1>
<h2 data-section-id="ne9bnz" data-start="9004" data-end="9033">Las VMs no se ven entre sí</h2>
<p data-start="9035" data-end="9097">Verificar que cada adaptador esté conectado al VMnet correcto.</p>
<p data-start="9099" data-end="9111">Error común:</p>
<pre class="overflow-visible! px-0!" data-start="9113" data-end="9158"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>NAT o Bridged en vez de Host-only</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="9160" data-end="9163">
<h2 data-section-id="1amevu5" data-start="9165" data-end="9191">pfSense no entrega DHCP</h2>
<p data-start="9193" data-end="9198">Ir a:</p>
<pre class="overflow-visible! px-0!" data-start="9200" data-end="9240"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Services → DHCP Server → LAN</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="9242" data-end="9258">Verificar rango:</p>
<pre class="overflow-visible! px-0!" data-start="9260" data-end="9298"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>172.16.0.2 – 172.16.63.254</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="9300" data-end="9303">
<h2 data-section-id="1os4pk3" data-start="9305" data-end="9339">No se puede acceder a la WebGUI</h2>
<p data-start="9341" data-end="9363">Desde consola pfSense:</p>
<pre class="overflow-visible! px-0!" data-start="9365" data-end="9389"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>ifconfig em1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="9391" data-end="9405">Debe aparecer:</p>
<pre class="overflow-visible! px-0!" data-start="9407" data-end="9434"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>inet 172.16.0.1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="9436" data-end="9470">Si no aparece, reasignar IP desde:</p>
<pre class="overflow-visible! px-0!" data-start="9472" data-end="9515"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>2 — Set interface(s) IP address</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="9517" data-end="9520">
<h2 data-section-id="vinx7d" data-start="9522" data-end="9542">Rendimiento lento</h2>
<h3 data-section-id="16npbo3" data-start="9544" data-end="9576">Reducir RAM de VMs inactivas</h3>
<p data-start="9578" data-end="9614">Apagar máquinas que no estén en uso.</p>
<h3 data-section-id="bpil38" data-start="9616" data-end="9652">Habilitar virtualización anidada</h3>
<pre class="overflow-visible! px-0!" data-start="9654" data-end="9720" data-is-last-node=""><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>VM → Settings → Processors → Virtualize Intel VT-x/EPT</span></code></pre></div></div></div></div></div></div></div></div></div></div></div></div></pre><!--EndFragment-->
</body>
</html>