<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">5.2 Entorno de Implementación — Hipervisor y Redes Virtuales</h1>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Responsable:</strong> Maikol Smit Gutiérrez Bello<br>
<strong>Requerimiento cubierto:</strong> Infraestructura base del entorno virtualizado<br>
<strong>Hipervisor:</strong> VMware Workstation Pro<br>
<strong>Dominio:</strong> sdmc.net</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Tabla de Contenido</h2>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Objetivo General</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Justificación del Hipervisor</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Arquitectura del Entorno Virtualizado</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Diseño de Redes Virtuales</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Fase 1 — Creación de Redes Virtuales en VMware</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Fase 2 — Instalación de FW-PFSENSE</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Fase 3 — Instalación de Servidores</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Fase 4 — Instalación de Equipos Cliente</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Verificación de Conectividad</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Especificaciones de Hardware Asignado</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Evidencias a Capturar</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Troubleshooting Común</li>
</ol>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">1. Objetivo General</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Desplegar en VMware Workstation Pro el entorno virtualizado completo de SurConnect IT Solutions, compuesto por cuatro zonas de red aisladas (WAN, LAN, Servidores Internos, DMZ) interconectadas exclusivamente a través del firewall FW-PFSENSE, y levantar todas las máquinas virtuales necesarias para que el resto del equipo pueda ejecutar sus configuraciones de servicio.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">2. Justificación del Hipervisor</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Se selecciona <strong>VMware Workstation Pro</strong> como hipervisor de tipo 2 para el entorno de laboratorio por las siguientes razones:</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Criterio | Justificación
-- | --
Redes virtuales aisladas | VMware permite crear hasta 10 redes virtuales internas (VMnet) sin adaptador físico, lo que replica exactamente la segmentación de zonas requerida
Múltiples adaptadores por VM | pfSense necesita 4 interfaces simultáneas (WAN, LAN, OPT1, OPT2) — VMware lo soporta de forma nativa
Modo de red "Host-only" | Permite redes completamente aisladas entre VMs sin salir al adaptador físico del host
Snapshots | Permiten revertir a un estado anterior si una configuración rompe la conectividad
Compatibilidad con ISOs | Soporta directamente los ISOs de pfSense, Windows Server 2022 y Ubuntu sin conversión

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">12. Troubleshooting Común</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Las VMs no se ven entre sí</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Verificar que los adaptadores de red de cada VM apuntan al VMnet correcto. Un error común es dejar el adaptador en NAT o Bridged en vez de Host-only.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">pfSense no asigna IPs por DHCP</h3>
<div role="group" aria-label="Código" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>pfSense WebGUI → Services → DHCP Server → LAN
</span></span><span>Verificar que el rango está activo: 172.16.0.2 – 172.16.63.254</span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">No se puede acceder a la WebGUI de pfSense</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Verificar desde la consola de pfSense (opción 8 — Shell):</p>
<div role="group" aria-label="Código en bash" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_10ocf_9 _ghost_10ocf_96" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">bash</div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span class="token token" style="color: rgb(112, 184, 255);">ifconfig</span><span> em1
</span></span><span><span></span><span class="token token" style="color: rgb(129, 136, 152);"># Debe mostrar inet 172.16.0.1</span></span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Si la IP no aparece, reasignar desde la opción 2 de la consola.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">VMs con rendimiento lento</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Reducir la RAM de VMs que no estén en uso activo</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Habilitar virtualización anidada en VMware: VM → Settings → Processors → Virtualize Intel VT-x/EPT</li></ul><!--EndFragment-->
</body>
</html>