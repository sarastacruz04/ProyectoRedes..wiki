* Bloque de partida: 172.16.0.0/16  (RFC 1918 — pendiente confirmación del docente)  

* Metodología: VLSM (Variable Length Subnet Masking). Se ordenan las zonas de mayor a menor cantidad de hosts requeridos y se asigna el prefijo mas pequeño que cubre la demanda incluyendo el crecimiento proyectado del 30%. Para las zonas de servidores (Internos y DMZ), se adopta /24 como estándar profesional, ya que proporciona 254 hosts útiles y es la mascara mas común en entornos empresariales para estas zonas, facilitando la administración y el crecimiento sin necesidad de rediseño.  

### Identificación de requerimientos de hosts (con crecimiento del 30%)  
![Identificación-de-requerimientos-de-hosts(con crecimiento del 30%)](https://github.com/sarastacruz04/ProyectoRedes./blob/main/images/Identificacion-de-requerimientos-de-hosts(con%20crecimiento%20del%2030%25).png)  

### Calculo de prefijos óptimos  
Para cada zona se determina la potencia de 2 inmediatamente superior al numero de hosts requeridos, y se calcula el prefijo correspondiente:
![Calculo-de-prefijos-óptimos](https://raw.githubusercontent.com/sarastacruz04/ProyectoRedes./main/images/Calculo-de-prefijos-óptimos.png)  

### Asignación de subredes — Tabla de direccionamiento completa  
Se asignan bloques contiguos desde la dirección de partida 172.16.0.0/16, comenzando con la zona de mayor tamaño (LAN):
![Asignación-de-subredes](https://raw.githubusercontent.com/sarastacruz04/ProyectoRedes./main/images/Asignacion-de-subredes—Tabla-de-direccionamiento-completa.png)




