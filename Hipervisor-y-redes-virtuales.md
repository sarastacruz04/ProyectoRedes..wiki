# 5.2 Entorno de Implementación — Hipervisor y Redes Virtuales

**Responsable:** Maikol Smit Gutiérrez Bello  
**Requerimiento cubierto:** Infraestructura base del entorno virtualizado  
**Hipervisor:** VMware Workstation Pro  
**Dominio:** `sdmc.net`

---
![Diagrama](https://raw.githubusercontent.com/sarastacruz04/ProyectoRedes./main/images/[VMSettings.jpeg]
![Diagrama](https://raw.githubusercontent.com/sarastacruz04/ProyectoRedes./main/images/[VisualNetwork.jpeg]

# Tabla de Contenido

1. Objetivo General  
2. Justificación del Hipervisor  
3. Arquitectura del Entorno Virtualizado  
4. Diseño de Redes Virtuales  
5. Fase 1 — Creación de Redes Virtuales en VMware  
6. Fase 2 — Instalación de FW-PFSENSE  
7. Fase 3 — Instalación de Servidores  
8. Fase 4 — Instalación de Equipos Cliente  
9. Verificación de Conectividad  
10. Especificaciones de Hardware Asignado  
11. Evidencias a Capturar  
12. Troubleshooting Común  

---

# 1. Objetivo General

Desplegar en VMware Workstation Pro el entorno virtualizado completo de **SurConnect IT Solutions**, compuesto por cuatro zonas de red aisladas (**WAN, LAN, Servidores Internos y DMZ**) interconectadas exclusivamente a través del firewall **FW-PFSENSE**, y levantar todas las máquinas virtuales necesarias para que el resto del equipo pueda ejecutar sus configuraciones de servicio.

---

# 2. Justificación del Hipervisor

Se selecciona **VMware Workstation Pro** como hipervisor de tipo 2 para el entorno de laboratorio por las siguientes razones:

| Criterio | Justificación |
|---|---|
| Redes virtuales aisladas | VMware permite crear hasta 10 redes virtuales internas (VMnet) sin adaptador físico, replicando exactamente la segmentación requerida |
| Múltiples adaptadores por VM | pfSense necesita 4 interfaces simultáneas (WAN, LAN, OPT1, OPT2) |
| Modo de red Host-only | Permite redes completamente aisladas entre VMs |
| Snapshots | Permiten revertir configuraciones si ocurre una falla |
| Compatibilidad con ISOs | Compatible con pfSense, Windows Server 2022 y Ubuntu |

---

# 3. Arquitectura del Entorno Virtualizado

```text
[ PC HOST — Maikol ]
│
├── VMnet0  (WAN)                  — Red hacia Internet simulado
├── VMnet1  (LAN)                  — 172.16.0.0/18
├── VMnet2  (Servidores Internos)  — 172.16.64.0/24
└── VMnet3  (DMZ)                  — 172.16.65.0/24
```

Todas las VMs están conectadas exclusivamente a redes internas (**Host-only**).  
El único punto de salida hacia WAN es **FW-PFSENSE**.

---

## Inventario de Máquinas Virtuales

| VM | Sistema Operativo | Zona | RAM | Disco | Interfaces |
|---|---|---|---|---|---|
| FW-PFSENSE | pfSense 2.7 (FreeBSD) | Todas | 2 GB | 20 GB | WAN, LAN, OPT1, OPT2 |
| SRV-AD | Windows Server 2022 | Servidores Internos | 4 GB | 60 GB | VMnet2 |
| SRV-FILES | Windows Server 2022 | Servidores Internos | 2 GB | 60 GB | VMnet2 |
| SRV-DHCP | Windows Server 2022 | Servidores Internos | 2 GB | 40 GB | VMnet2 |
| SRV-WEB | Ubuntu Server 22.04 LTS | DMZ | 2 GB | 20 GB | VMnet3 |
| PC-WIN-01 | Windows 11 Pro | LAN | 4 GB | 60 GB | VMnet1 |
| PC-WIN-02 | Windows 11 Pro | LAN | 4 GB | 60 GB | VMnet1 |
| PC-LNX-01 | Ubuntu Desktop 22.04 | LAN | 2 GB | 30 GB | VMnet1 |

---

# 4. Diseño de Redes Virtuales

| VMnet | Nombre lógico | Subred | Modo VMware | Gateway (pfSense) |
|---|---|---|---|---|
| VMnet1 | LAN | 172.16.0.0/18 | Host-only | 172.16.0.1 |
| VMnet2 | Servidores Internos | 172.16.64.0/24 | Host-only | 172.16.64.1 |
| VMnet3 | DMZ | 172.16.65.0/24 | Host-only | 172.16.65.1 |
| VMnet0 | WAN | 172.16.66.0/30 | Host-only | 172.16.66.1 |

> **Nota:** Todas las redes utilizan modo **Host-only** para garantizar el aislamiento total entre zonas. El tráfico entre zonas solo fluye a través de **FW-PFSENSE**.

---

# 5. Fase 1 — Creación de Redes Virtuales en VMware

## Acceder al Virtual Network Editor

```text
VMware Workstation → Edit → Virtual Network Editor → Change Settings
```

Ejecutar como administrador.

---

## Crear VMnet1 — LAN

```text
Add Network → VMnet1
Tipo: Host-only
Desmarcar: Use local DHCP service
Subnet IP: 172.16.0.0
Subnet Mask: 255.255.192.0
```

---

## Crear VMnet2 — Servidores Internos

```text
Add Network → VMnet2
Tipo: Host-only
Desmarcar: Use local DHCP service
Subnet IP: 172.16.64.0
Subnet Mask: 255.255.255.0
```

---

## Crear VMnet3 — DMZ

```text
Add Network → VMnet3
Tipo: Host-only
Desmarcar: Use local DHCP service
Subnet IP: 172.16.65.0
Subnet Mask: 255.255.255.0
```

---

## Crear VMnet0 — WAN (Simulada)

```text
Add Network → VMnet0
Tipo: Host-only
Subnet IP: 172.16.66.0
Subnet Mask: 255.255.255.252
```

---

# 6. Fase 2 — Instalación de FW-PFSENSE

FW-PFSENSE es el núcleo de la arquitectura y debe desplegarse primero.

---

## Crear la VM

```text
New Virtual Machine → Custom
ISO: pfSense-CE-2.7.x-RELEASE-amd64.iso
Guest OS: FreeBSD 64-bit
RAM: 2048 MB
Disco: 20 GB
```

---

## Asignar las 4 Interfaces de Red

| Adaptador | VMnet | Interfaz pfSense | IP |
|---|---|---|---|
| Network Adapter 1 | VMnet0 | em0 (WAN) | 172.16.66.2 |
| Network Adapter 2 | VMnet1 | em1 (LAN) | 172.16.0.1 |
| Network Adapter 3 | VMnet2 | em2 (OPT1) | 172.16.64.1 |
| Network Adapter 4 | VMnet3 | em3 (OPT2) | 172.16.65.1 |

---

## Asignación de Interfaces

```text
Should VLANs be set up now? → n

Enter the WAN interface name: em0
Enter the LAN interface name: em1
Enter the Optional 1 interface name: em2
Enter the Optional 2 interface name: em3
```

---

## Configuración de IPs desde Consola

Seleccionar:

```text
2 — Set interface(s) IP address
```

### WAN

```text
Interface: em0
IPv4: 172.16.66.2
Mask: 30
Gateway: 172.16.66.1
```

### LAN

```text
Interface: em1
IPv4: 172.16.0.1
Mask: 18
```

### OPT1 — Servidores Internos

```text
Interface: em2
IPv4: 172.16.64.1
Mask: 24
```

### OPT2 — DMZ

```text
Interface: em3
IPv4: 172.16.65.1
Mask: 24
```

---

## Acceso a la WebGUI

Desde cualquier VM de la LAN:

```text
http://172.16.0.1
```

Credenciales:

```text
Usuario: admin
Contraseña: pfsense
```

---

# 7. Fase 3 — Instalación de Servidores

## SRV-AD — Active Directory

| Parámetro | Valor |
|---|---|
| SO | Windows Server 2022 |
| IP | 172.16.64.2 |
| Gateway | 172.16.64.1 |
| DNS | 127.0.0.1 |
| RAM | 4096 MB |
| Disco | 60 GB |
| Red | VMnet2 |

---

## SRV-FILES — Servidor de Archivos

| Parámetro | Valor |
|---|---|
| IP | 172.16.64.3 |
| Gateway | 172.16.64.1 |
| DNS | 172.16.64.2 |
| RAM | 2048 MB |
| Disco | 60 GB |
| Red | VMnet2 |

---

## SRV-DHCP — Servidor DHCP

| Parámetro | Valor |
|---|---|
| IP | 172.16.64.4 |
| Gateway | 172.16.64.1 |
| DNS | 172.16.64.2 |
| RAM | 2048 MB |
| Disco | 40 GB |
| Red | VMnet2 |

> **Nota:** El rol DHCP puede consolidarse en SRV-AD si se requiere optimización de recursos.

---

## SRV-WEB — Servidor Web DMZ

| Parámetro | Valor |
|---|---|
| SO | Ubuntu Server 22.04 LTS |
| IP | 172.16.65.2 |
| Gateway | 172.16.65.1 |
| DNS | 172.16.64.2 |
| RAM | 2048 MB |
| Disco | 20 GB |
| Red | VMnet3 |

---

## Configuración Estática en Ubuntu

Archivo:

```bash
/etc/netplan/00-installer-config.yaml
```

Contenido:

```yaml
network:
  ethernets:
    ens33:
      dhcp4: no
      addresses: [172.16.65.2/24]
      gateway4: 172.16.65.1
      nameservers:
        addresses: [172.16.64.2]
  version: 2
```

Aplicar configuración:

```bash
sudo netplan apply
```

---

# 8. Fase 4 — Instalación de Equipos Cliente

Los clientes reciben IP por DHCP desde SRV-DHCP o pfSense.

---

## PC-WIN-01 y PC-WIN-02

| Parámetro | Valor |
|---|---|
| SO | Windows 11 Pro |
| RAM | 4096 MB |
| Disco | 60 GB |
| Red | VMnet1 |
| DNS | 172.16.64.2 |

---

## PC-LNX-01

| Parámetro | Valor |
|---|---|
| SO | Ubuntu Desktop 22.04 |
| RAM | 2048 MB |
| Disco | 30 GB |
| Red | VMnet1 |

---

# 9. Verificación de Conectividad

## Desde PC-WIN-01 hacia Servidores Internos

```cmd
ping 172.16.64.2
ping 172.16.64.3
ping 172.16.64.4
```

---

## Desde PC-WIN-01 hacia DMZ

```cmd
ping 172.16.65.2
```

---

## Verificar Gateway

```cmd
tracert 172.16.64.2
```

El primer salto debe ser:

```text
172.16.0.1
```

---

## Verificar DHCP

```cmd
ipconfig /all
```

Debe mostrar:

```text
IP: 172.16.0.x
DNS: 172.16.64.2
```

---

## Verificar WebGUI pfSense

Abrir navegador:

```text
http://172.16.0.1
```

---

# 10. Especificaciones de Hardware del Host

| Recurso | Recomendado | Observaciones |
|---|---|---|
| RAM | 20 GB | 8 VMs simultáneas |
| CPU | 4 núcleos / 8 hilos | VT-x habilitado |
| Almacenamiento | 400 GB SSD | Mejor rendimiento |
| SO Host | Windows 10/11 64-bit | Compatible con VMware |

---

## Recomendación de Rendimiento

No es necesario mantener todas las VMs encendidas simultáneamente.

Durante configuración de Active Directory:

```text
pfSense + SRV-AD + 1 cliente Windows
```

es suficiente.

---

# 11. Evidencias a Capturar

| Código | Evidencia |
|---|---|
| E-M01 | Virtual Network Editor mostrando las 4 VMnets |
| E-M02 | FW-PFSENSE con las 4 interfaces |
| E-M03 | WebGUI de pfSense accesible |
| E-M04 | Dashboard de pfSense con IPs |
| E-M05 | Ping exitoso hacia SRV-AD |
| E-M06 | Ping exitoso hacia SRV-WEB |
| E-M07 | Tracert mostrando pfSense |
| E-M08 | ipconfig /all mostrando DHCP y DNS |

---

# 12. Troubleshooting Común

## Las VMs no se ven entre sí

Verificar que cada adaptador esté conectado al VMnet correcto.

Error común:

```text
NAT o Bridged en vez de Host-only
```

---

## pfSense no entrega DHCP

Ir a:

```text
Services → DHCP Server → LAN
```

Verificar rango:

```text
172.16.0.2 – 172.16.63.254
```

---

## No se puede acceder a la WebGUI

Desde consola pfSense:

```bash
ifconfig em1
```

Debe aparecer:

```text
inet 172.16.0.1
```

Si no aparece, reasignar IP desde:

```text
2 — Set interface(s) IP address
```

---

## Rendimiento lento

### Reducir RAM de VMs inactivas

Apagar máquinas que no estén en uso.

### Habilitar virtualización anidada

```text
VM → Settings → Processors → Virtualize Intel VT-x/EPT
```