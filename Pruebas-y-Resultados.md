# Cómo se verificó que la navegación funciona.
## Prueba de Ping
### Desde la Laptop de Anita (192.168.0.100), se realizaron las siguientes pruebas:
ping 208.67.220.220 (Netflix Server) → Éxito
# Problemas encontrados y soluciones aplicadas.
## Topología inicial: Se configuró una topología compleja con un switch y access points, pero no funcionó.
Solución: Se simplificó usando solo un router inalámbrico.

## Proveedor de Internet: Inicialmente no se consideró la conexión al ISP.
Solución: Se usó un módem como proveedor de Internet.

## Servidor DNS: Se intentó configurar un DNS local que no funcionó correctamente.
Solución: Se movió la gestión del DNS al servidor que hostea Netflix.

## Conexiones de cables: Problemas con el tipo de cables usados entre módem y nube.
Solución: Se usaron cables coaxiales para la conexión con el ISP.

## Frecuencias inalámbricas: Solo se habilitó 5 GHz y algunos dispositivos no se conectaban.
Solución: Se habilitó la red de 2.4 GHz para mayor compatibilidad.

# Reflexión sobre el proyecto.
 La red fue diseñada correctamente, permitiendo la conectividad entre los dispositivos de la familia y Netflix...
