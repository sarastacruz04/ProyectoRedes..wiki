## Retos y Soluciones — Control de Acceso Perimetral (5.3)

**Reto 1:** SquidGuard no bloquea tráfico HTTPS.
**Solución:** Usar filtrado por dominio/SNI sin SSL Inspection. SquidGuard identifica el dominio desde el handshake TLS sin descifrar el contenido.

**Reto 2:** Autenticación AD falla con firewall activo.
**Solución:** Verificar que las reglas de puertos AD (sección 4.4) estén configuradas antes de unir clientes al dominio. Ejecutar `gpresult /r` en el cliente para confirmar GPOs aplicadas.

**Reto 3:** Conflictos de orden en reglas de firewall.
**Solución:** Revisar el orden en pfSense y usar `Diagnostics → Test Rule` para verificar qué regla coincide con un paquete específico.

**Reto 4:** NAT hairpin — clientes LAN no acceden a sdmc.net por nombre.
**Solución:** SRV-AD resuelve sdmc.net directamente a la IP privada de la DMZ (split-horizon DNS), evitando que los clientes pasen por la WAN para acceder al portal.