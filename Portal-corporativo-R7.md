# 5.6 Servidor Web Corporativo en la DMZ

**Responsable:** Camilo Andrés Gutiérrez Barriga  
**Requerimiento cubierto:** R7 — Servidor web corporativo en la DMZ  
**Servidor:** SRV-WEB — IP 172.16.65.2 — Ubuntu Server 22.04 LTS — Zona DMZ  
**Dominio:** sdmc.net  
**Tecnología:** Nginx + HTTPS (certificado autofirmado)

---

## 1. Objetivo

Implementar en SRV-WEB (172.16.65.2) el portal corporativo de SurConnect IT Solutions accesible desde los equipos de la LAN mediante HTTPS, con el dominio sdmc.net resuelto por el servidor DNS interno (SRV-AD).

---

## 2. Arquitectura

```
[ LAN: 172.16.0.0/18 ]         [ DMZ: 172.16.65.0/24 ]
  PC-WIN-01 (172.16.0.x) ────► SRV-WEB (172.16.65.2)
  PC-WIN-02 (172.16.0.x) ────► Nginx + HTTPS
                                Portal: sdmc.net

  FW-PFSENSE
  - Permite TCP 443 LAN → DMZ
  - NAT Port Forwarding WAN → 172.16.65.2:443
```

---

## 3. Tecnología seleccionada

Se selecciona Nginx como servidor web por las siguientes razones:

- Más liviano que Apache para servir archivos estáticos
- Configuración de HTTPS más directa
- Menor superficie de ataque en zona DMZ
- Soporte nativo en Ubuntu Server 22.04 LTS

---

## 4. Estructura del sitio web

```
/var/www/sdmc.net/html/
├── index.html
├── css/
│   └── styles.css
└── img/
```

El portal incluye las siguientes secciones:

| Sección | Descripción |
|---|---|
| Hero | Presentación corporativa con estado del servidor y dominio sdmc.net |
| Portal del empleado | Accesos rápidos internos: Servidor de Archivos, AD, Soporte TI |
| Servicios | 5 servicios de SurConnect IT Solutions |
| Sobre nosotros | Misión, visión y descripción de la empresa |
| Equipo | 4 integrantes del proyecto |
| Footer | Dominio sdmc.net, estado de sistemas, copyright 2026 |

---

## 5. Comandos de instalación y configuración

### 5.1 Actualizar el sistema

```bash
sudo apt update && sudo apt upgrade -y
```

### 5.2 Instalar Nginx

```bash
sudo apt install nginx -y
sudo systemctl status nginx
```

### 5.3 Crear carpeta del sitio

```bash
sudo mkdir -p /var/www/sdmc.net/html
sudo chown -R $USER:$USER /var/www/sdmc.net/html
sudo chmod -R 755 /var/www/sdmc.net
```

### 5.4 Crear certificado HTTPS autofirmado

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/sdmc.net.key \
  -out /etc/ssl/certs/sdmc.net.crt \
  -subj "/C=CO/ST=Cundinamarca/L=Bogota/O=SurConnect IT Solutions/CN=sdmc.net"
```

### 5.5 Configurar Nginx

```bash
sudo nano /etc/nginx/sites-available/sdmc.net
```

Contenido del archivo:

```nginx
server {
    listen 80;
    server_name sdmc.net www.sdmc.net;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name sdmc.net www.sdmc.net;

    ssl_certificate     /etc/ssl/certs/sdmc.net.crt;
    ssl_certificate_key /etc/ssl/private/sdmc.net.key;

    root /var/www/sdmc.net/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Guardar: Ctrl+O — Salir: Ctrl+X

### 5.6 Activar el sitio

```bash
sudo ln -s /etc/nginx/sites-available/sdmc.net /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 5.7 Abrir firewall del servidor

```bash
sudo ufw allow 'Nginx Full'
sudo ufw allow 22
sudo ufw enable
```

---

## 6. Registro DNS — coordinado con Sara (SRV-AD)

Para que sdmc.net resuelva desde la LAN, Sara ejecuta esto en SRV-AD:

```powershell
Add-DnsServerResourceRecordA `
  -Name "sdmc" `
  -ZoneName "sdmc.net" `
  -IPv4Address "172.16.65.2" `
  -TimeToLive 01:00:00
```

---

## 7. Validación

| Prueba | Desde | Resultado esperado |
|---|---|---|
| https://sdmc.net | PC-WIN-01 (LAN) | Portal carga correctamente |
| https://sdmc.net | WAN simulada | Portal accesible via NAT |
| http://sdmc.net | PC-WIN-01 (LAN) | Redirige a HTTPS automáticamente |

---

## 8. Evidencias a capturar

| Código | Evidencia |
|---|---|
| E-W01 | sudo systemctl status nginx mostrando active (running) |
| E-W02 | Portal https://sdmc.net cargando desde PC-WIN-01 |
| E-W03 | Sección Portal del Empleado visible en el sitio |
| E-W04 | Acceso desde WAN simulada al portal |

---

## 9. Preguntas guía respondidas

**¿Qué protocolo garantiza la confidencialidad del tráfico web entre cliente y servidor?**  
HTTPS (HTTP sobre TLS). Se configura con un certificado autofirmado válido 365 días generado con OpenSSL. Aunque los navegadores muestran advertencia por no estar firmado por una CA pública, el cifrado es funcional y equivalente para el entorno de laboratorio.

**¿Cómo se gestiona la resolución del nombre del dominio corporativo dentro de la red?**  
El servidor DNS interno (SRV-AD en 172.16.64.2) tiene un registro A que apunta sdmc.net hacia 172.16.65.2. Los clientes de la LAN tienen configurado 172.16.64.2 como servidor DNS via DHCP, por lo que resuelven sdmc.net sin salir a Internet.

**¿Debe el servidor DNS estar en la DMZ o en los Servidores Internos?**  
En la zona de Servidores Internos. Si estuviera en la DMZ quedaría expuesto a Internet y sería vulnerable a ataques de envenenamiento de caché (DNS cache poisoning). Su ubicación interna lo protege detrás del firewall.

---

**Documentado por:** Camilo Andrés Gutiérrez Barriga  
**Asignatura:** Redes y Comunicación de Datos — 2026-1  
**Empresa:** SurConnect IT Solutions  
**Servidor:** SRV-WEB · 172.16.65.2 · Ubuntu Server 22.04 LTS  
**Dominio:** sdmc.net
