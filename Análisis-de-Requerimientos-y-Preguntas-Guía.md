### ¿Cuántos hosts requiere cada zona considerando crecimiento del 30%?  
La LAN debe soportar 11.700 hosts (9.000 x 1.30). La zona de servidores internos y la DMZ utilizan mascara /24 (254 hosts útiles cada una), lo que proporciona margen real de crecimiento y sigue el estándar profesional para zonas de servidores. El enlace WAN requiere únicamente 2 hosts (firewall e ISP), por lo que un /30 es suficiente y eficiente.  

### ¿Qué prefijo de subred es el mas eficiente para cada zona?  
* LAN: /18 (16.382 hosts útiles), el bloque mas pequeño que supera el requerimiento de 11.700 hosts.  
* Servidores internos: /24 (254 hosts útiles), estándar profesional para zonas de servidores que garantiza margen real de crecimiento sin necesidad de rediseño.  
* DMZ: /24 (254 hosts útiles), mismo criterio que servidores internos; permite escalar servicios públicos sin cambiar el esquema de direccionamiento.  
* Enlace WAN: /30 (2 hosts útiles), mínimo posible para un enlace punto a punto.




