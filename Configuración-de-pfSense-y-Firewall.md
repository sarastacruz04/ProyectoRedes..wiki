# Control de Acceso y Seguridad Perimetral — 5.3

**Responsable:** Diego Gomez Papagayo  
**Requerimiento cubierto:** R2, R3 y R7 — Control de acceso perimetral y filtrado web  
**Dispositivo:** FW-PFSENSE — pfSense 2.7 — Todas las zonas  
**Dominio:** `sdmc.net`  1. 1. 1. 
**Tecnología:** pfSense + Squid + SquidGuard

-----

## 1. Introducción

El punto 5.3 del proyecto exige configurar el dispositivo de control de acceso —implementado con pfSense— para aplicar las políticas de seguridad perimetral que responden a los requerimientos R2, R3 y R7 del Gerente de TI. El principio guía es el de **mínimo privilegio**: cada zona de la red solo puede acceder a los recursos y puertos estrictamente necesarios. El tráfico no contemplado explícitamente es denegado por defecto.

---

## 2. Arquitectura de Zonas y Dispositivo de Control de Acceso

### 2.1 Dispositivo de control de acceso — pfSense

pfSense es una distribución de firewall de código abierto basada en FreeBSD que cumple simultáneamente las funciones de router, firewall con inspección de estado (SPI) y controlador de acceso entre zonas. Fue seleccionado por los siguientes motivos:

- Interfaz web de administración (WebGUI) que facilita la gestión de reglas.
- Soporte nativo de múltiples interfaces (LAN, WAN, OPT1…) para separar zonas.
- Integración con Squid Proxy y SquidGuard para filtrado de contenido web.
- NAT configurable para traducir direcciones de la LAN hacia Internet.
- Reglas de firewall con control granular por protocolo, puerto, IP origen y destino.

> **Nota sobre arquitectura de proxy:** El filtrado de contenido web (R3) se implementa mediante Squid + SquidGuard instalados directamente en pfSense, no como servidor separado. No existe un servidor SRV-PROXY independiente en la DMZ.

### 2.2 Zonas de red

| Zona | Interfaz pfSense | Descripción |
|------|-----------------|-------------|
| LAN | em1 (LAN) | Equipos cliente de los empleados. Acceso a Internet filtrado. |
| Servidores Internos | em2 (OPT1) | SRV-AD (172.16.64.2), DNS, servidor de archivos. No accesibles desde Internet. |
| DMZ | em3 (OPT2) | Servidor web corporativo sdmc.net. Accesible desde LAN e Internet de forma controlada. |
| WAN | em0 (WAN) | Salida hacia Internet. IP: 172.16.66.2 |

---

## 3. Principio de Mínimo Privilegio

Todas las interfaces de pfSense tienen habilitada la regla implícita **deny all** al final de su lista. Cualquier tráfico que no coincida con una regla de permiso explícita es bloqueado automáticamente. Las reglas se evalúan de arriba hacia abajo; la primera coincidencia determina la acción.

> **Nota:** En pfSense, las reglas se aplican en la interfaz de **ingreso** del paquete. Para controlar tráfico que sale de la LAN hacia otras zonas, la regla se crea en la interfaz LAN.

---

## 4. R2 — Control de Acceso para Administración Remota

### 4.1 Política aplicada

La administración remota de todos los servidores se restringe exclusivamente a:

- **SSH** — puerto TCP 22 → servidores Linux.
- **RDP** — puerto TCP 3389 → servidores Windows.

Se bloquea explícitamente: TeamViewer, AnyDesk, VNC, Telnet y cualquier otro protocolo de acceso remoto.

### 4.2 Análisis por capa TCP/IP

La restricción opera en la **capa de transporte (Capa 4)**. pfSense inspecciona el número de puerto destino para decidir si permite o bloquea. No se requiere inspección de capa de aplicación.

### 4.3 Reglas — Interfaz Servidores Internos (OPT1)

| Zona Origen | Destino | Puerto / Proto | Acción | Justificación |
|-------------|---------|---------------|--------|---------------|
| LAN | Servidores Internos — Linux | TCP 22 (SSH) | ✅ PERMITIR | Administración autorizada servidores Linux. |
| LAN | Servidores Internos — Windows | TCP 3389 (RDP) | ✅ PERMITIR | Administración autorizada servidores Windows. |
| LAN | Servidores Internos | TCP 5938 (TeamViewer) | ❌ DENEGAR | Bloqueo explícito de TeamViewer. |
| LAN | Servidores Internos | TCP 443/6568 (AnyDesk) | ❌ DENEGAR | Bloqueo explícito de AnyDesk. |
| LAN | Servidores Internos | TCP 5900 (VNC) | ❌ DENEGAR | Bloqueo explícito de VNC. |
| LAN | Servidores Internos | TCP 23 (Telnet) | ❌ DENEGAR | Bloqueo de Telnet (protocolo inseguro). |
| LAN | Servidores Internos | Cualquier otro | ❌ DENEGAR | Regla implícita. Todo lo no permitido es bloqueado. |

### 4.4 Reglas — Puertos de Active Directory (Dependencia con 5.4)

> ⚠️ **CRÍTICO:** Sin estas reglas, los clientes Windows no podrán unirse al dominio sdmc.net ni aplicar las GPOs. La autenticación Kerberos fallará con el error *"The domain sdmc.net could not be contacted"*.

| Protocolo | Puerto | Acción | Función en Active Directory |
|-----------|--------|--------|----------------------------|
| TCP/UDP | 53 | ✅ PERMITIR | DNS — resolución de nombres del dominio sdmc.net |
| TCP/UDP | 88 | ✅ PERMITIR | Kerberos — autenticación principal de AD |
| TCP | 135 | ✅ PERMITIR | RPC Endpoint Mapper |
| TCP | 389 | ✅ PERMITIR | LDAP — consultas al directorio |
| UDP | 389 | ✅ PERMITIR | LDAP UDP — clientes legacy |
| TCP | 445 | ✅ PERMITIR | SMB — distribución de SYSVOL y GPOs |
| TCP | 636 | ✅ PERMITIR | LDAPS — LDAP sobre SSL |
| TCP | 3268 | ✅ PERMITIR | Global Catalog |
| TCP | 3269 | ✅ PERMITIR | Global Catalog SSL |
| TCP | 49152-65535 | ✅ PERMITIR | RPC dinámico — herramientas admin remotas |
| UDP | 123 | ✅ PERMITIR | NTP — sincronización horaria crítica para Kerberos |

> **Nota NTP:** Kerberos v5 requiere que la diferencia horaria entre SRV-AD y los clientes sea máximo 5 minutos. SRV-AD actúa como servidor NTP de los clientes LAN.

### 4.5 Reglas — Interfaz DMZ para administración

| Zona Origen | Destino | Puerto / Proto | Acción | Justificación |
|-------------|---------|---------------|--------|---------------|
| LAN | DMZ — Servidor Web (Linux) | TCP 22 (SSH) | ✅ PERMITIR | Administración del servidor web por SSH. |
| LAN | DMZ | TCP 5938/443 (TeamViewer/AnyDesk) | ❌ DENEGAR | Bloqueo de acceso remoto no autorizado. |
| LAN | DMZ | Cualquier otro | ❌ DENEGAR | Principio de mínimo privilegio. |

### 4.6 Pasos para crear una regla en pfSense

1. Ir a **Firewall → Rules** → seleccionar la interfaz (LAN, OPT1, OPT2).
2. Clic en **Add** (flecha hacia arriba).
3. Completar: Action, Protocol, Source, Destination, Destination Port Range.
4. Agregar Description.
5. **Save → Apply Changes**.
6. Verificar en **Diagnostics → Packet Capture** o **Status → System Logs → Firewall**.

---

## 5. R3 — Filtrado de Internet desde la LAN

### 5.1 Firewall de paquetes vs. proxy con filtrado de contenido

| Característica | Firewall de paquetes | Proxy con filtrado de contenido |
|----------------|---------------------|--------------------------------|
| Capa de operación | Capa 3/4 (IP, TCP/UDP) | Capa 7 (Aplicación — HTTP/S) |
| Criterio de filtrado | IP, puerto, protocolo | URL, dominio, categoría de contenido |
| Filtrado por categoría | No soportado | Sí, mediante bases de datos (Shallalist) |
| Solución para R3 | ❌ Insuficiente | ✅ Apropiada |

### 5.2 Solución: Squid + SquidGuard en pfSense

- **Squid:** proxy caché HTTP/HTTPS que actúa como intermediario entre la LAN e Internet.
- **SquidGuard:** plugin de filtrado de URL que bloquea por categorías usando blacklists.
- **Decisión SSL:** Se usa filtrado por dominio/SNI **sin SSL Inspection**, evitando la necesidad de instalar certificados en los clientes.

### 5.3 Instalación y configuración

**Paso 1 — Instalar paquetes**
- `System → Package Manager → Available Packages`
- Instalar `squid` y `squidguard`

**Paso 2 — Configurar Squid**
- `Services → Squid Proxy Server → General`
- Enable Squid: ✅ | Interface: LAN | Transparent HTTP Proxy: ✅
- Save

**Paso 3 — Configurar SquidGuard**
- `Services → SquidGuard Proxy Filter → Blacklist`
- URL: `http://www.shallalist.de/Downloads/shallalist.tar.gz` → Download
- `Common ACL → Target Rules` → bloquear: `adult/porn`, `violence`, `gambling`, `hate`
- Save → Apply → Reiniciar SquidGuard

**Paso 4 — Reglas para forzar el proxy**

| Zona Origen | Destino | Puerto | Acción | Justificación |
|-------------|---------|--------|--------|---------------|
| LAN | Cualquier destino | TCP 80 | ✅ PERMITIR | HTTP interceptado por Squid. |
| LAN | Cualquier destino | TCP 443 | ✅ PERMITIR | HTTPS filtrado por SquidGuard vía SNI. |
| LAN | Cualquier destino | TCP 8080 | ❌ DENEGAR | Bloquear proxies alternativos. |
| LAN | Cualquier destino | TCP 3128 externo | ❌ DENEGAR | Evitar bypass del proxy. |

---

## 6. R7 — Servidor Web Corporativo en la DMZ

### 6.1 Política de acceso

El portal **sdmc.net** alojado en la DMZ es accesible desde:
- **LAN:** HTTPS (TCP 443) al dominio sdmc.net.
- **Internet (WAN):** HTTPS (TCP 443) únicamente al servidor web.

La DMZ **no puede** iniciar conexiones hacia la LAN ni hacia los servidores internos.

### 6.2 Reglas — Interfaz LAN hacia DMZ

| Zona Origen | Destino | Puerto | Acción | Justificación |
|-------------|---------|--------|--------|---------------|
| LAN | DMZ — Servidor Web | TCP 443 | ✅ PERMITIR | Acceso al portal sdmc.net. |
| LAN | DMZ — Servidor Web | TCP 80 | ✅ PERMITIR | HTTP redirigido a HTTPS. |
| LAN | DMZ (otros) | Cualquier puerto | ❌ DENEGAR | Mínimo privilegio. |

### 6.3 Reglas — Interfaz WAN (NAT + Firewall)

Configuración de Port Forwarding:
- `Firewall → NAT → Port Forward → Add`
- Interface: WAN | Protocol: TCP | Destination Port: 443
- Redirect Target IP: IP del servidor web en DMZ | Redirect Target Port: 443
- ✅ Crear regla de firewall automáticamente

| Zona Origen | Destino | Puerto | Acción | Justificación |
|-------------|---------|--------|--------|---------------|
| WAN | DMZ — Servidor Web | TCP 443 | ✅ PERMITIR | Acceso público a sdmc.net vía NAT. |
| WAN | DMZ — Servidor Web | TCP 80 | ✅ PERMITIR | HTTP redirigido a HTTPS. |
| WAN | DMZ (otros) | Cualquier puerto | ❌ DENEGAR | Internet no accede a otros servicios. |
| WAN | Servidores Internos | Cualquier puerto | ❌ DENEGAR | Internet no accede a la red interna. |

### 6.4 Reglas — Tráfico saliente desde DMZ

| Zona Origen | Destino | Puerto | Acción | Justificación |
|-------------|---------|--------|--------|---------------|
| DMZ | LAN | Cualquier puerto | ❌ DENEGAR | DMZ no inicia conexiones a LAN. |
| DMZ | Servidores Internos | TCP/UDP 53 | ✅ PERMITIR | DNS interno para resolver nombres. |
| DMZ | Servidores Internos | Cualquier otro | ❌ DENEGAR | Mínimo privilegio. |
| DMZ | WAN | TCP 80, 443 | ✅ PERMITIR | Actualizaciones del servidor web. |
| DMZ | WAN | Cualquier otro | ❌ DENEGAR | Mínimo privilegio. |

### 6.5 Resolución DNS para sdmc.net

El servidor DNS interno (SRV-AD, 172.16.64.2) tiene un registro A que apunta `sdmc.net` a la IP privada del servidor web en la DMZ. Así los clientes de la LAN resuelven el dominio sin pasar por Internet.

> **¿Por qué el DNS no está en la DMZ?** Si estuviera en la DMZ quedaría expuesto a Internet y sería vulnerable a ataques de envenenamiento de caché (DNS cache poisoning).

---

## 7. Matriz de Control de Acceso Inter-zona

| Origen → | LAN | Servidores Internos | DMZ | WAN |
|----------|-----|--------------------|----|-----|
| **LAN** | — | SSH(22), RDP(3389). AD: 53,88,135,389,445,636,3268,3269,49152-65535. NTP(123). | HTTPS(443), HTTP(80) a sdmc.net. | HTTP/S filtrado por Squid+SquidGuard. |
| **Servidores Internos** | Respuestas a solicitudes de LAN. | — | DNS(53). | Denegado. |
| **DMZ** | Denegado. | DNS(53) hacia SRV-AD. | — | HTTP/S para actualizaciones. |
| **WAN** | Denegado. | Denegado. | HTTPS(443), HTTP(80) a sdmc.net vía NAT. | — |

---

## 8. Respuestas a Preguntas Guía

**¿En qué interfaz se aplican las reglas para tráfico originado en la LAN?**
En la interfaz **LAN (em1)**. Las reglas actúan sobre el tráfico en la interfaz de ingreso. El tráfico que inicia en la LAN entra al firewall por la interfaz LAN, por lo tanto las reglas se definen allí.

**¿Y para tráfico entrante desde Internet hacia la DMZ?**
En la interfaz **WAN (em0)**. Combinado con NAT Port Forwarding, pfSense redirige el tráfico HTTPS de WAN hacia la IP privada del servidor web en la DMZ.

**¿Qué diferencia hay entre firewall de paquetes y proxy con filtrado de contenido?**
Un firewall de paquetes opera en capas 3/4 y filtra por IP, puerto y protocolo. No puede filtrar por categoría de contenido. Un proxy opera en capa 7 e inspecciona URLs y dominios, permitiendo bloquear por categoría. Para R3, el proxy es la solución apropiada.

**¿En qué capa opera la restricción por protocolo/puerto (R2)?**
En la **capa de transporte (Capa 4)**. pfSense inspecciona el puerto destino (22 SSH, 3389 RDP) sin necesidad de inspección de capas superiores.

**¿Por qué el DNS debe estar en la zona interna y no en la DMZ?**
Si el DNS estuviera en la DMZ quedaría expuesto a Internet, siendo vulnerable a DNS cache poisoning. En la zona interna está protegido por pfSense.



