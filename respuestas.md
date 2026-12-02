# Respuestas
UD3 Servidores de aplicaciones

Nombre y apellidos: Manuel Kui Ropero Porras
Grupo: 2ºDAW

1. ¿Qué diferencia hay entre un servidor web y uno de aplicaciones?
Pon un ejemplo de contenido estático y otro dinámico de tu práctica.
De las tres capas, ¿cuál no tiene un servidor propio y qué
consecuencia tiene al reiniciar?
Un servidor web entrega archivos estáticos tal como están guardados, mientras que un servidor de aplicaciones ejecuta código en el servidor para construir respuestas dinámicas en cada petición. En mi práctica, hola/index.html es un ejemplo estático porque siempre muestra las 09:00, mientras que hola/hora.jsp (o /carta/productos) es dinámico porque genera la respuesta en tiempo real. De las tres capas, falta un servidor propio para la capa de datos, por lo que todo se almacena en memoria y se pierde (como el contador de visitas o los pedidos) al reiniciar o redesplegar.
2. ¿Cuándo se ejecutaron init(), doGet() y destroy()? ¿Por qué el
contador volvió a 1? ¿Qué relación hay entre una JSP y un servlet?
El método init() se ejecutó una sola vez en la primera petición tras arrancar o desplegar la aplicación, doGet() en cada consulta GET del navegador y destroy() una vez al detenerla o sobrescribirla. El contador volvió a 1 porque al parar la aplicación se destruye la instancia del servlet y se pierde su estado en memoria, creándose una instancia nueva al volver a arrancarla. En cuanto a su relación, Tomcat traduce cada archivo .jsp a una clase Java que es un servlet (hora_jsp.java) y la compila al recibir la primera solicitud.
3. ¿Qué hace mvn package antes de generar el WAR? ¿Por qué no se
incluye en él la API de Servlets? ¿Para qué sirve web.xml?
Antes de empaquetar el WAR, mvn package valida el POM, compila el código fuente y los tests y ejecuta las pruebas unitarias, deteniéndose sin generar el archivo si alguna falla. La API de Servlets no se incluye dentro del WAR porque tiene ámbito provided, ya que la aporta el propio servidor Tomcat en tiempo de ejecución. Por último, web.xml es el descriptor de despliegue que asocia las rutas URL con cada servlet y define la página de bienvenida y las páginas de error personalizadas como el 404.
4. ¿Cómo llegó el error de la 1.1.0 a producción? ¿Por qué la
corrección es la 1.1.1 y no la 1.2.0? ¿Qué habría cambiado con
blue-green o con canary?
El error de los 45 € llegó a producción porque ninguna prueba unitaria verificaba el rango de precios, de modo que los tests pasaron en verde y el WAR se desplegó directamente. Se numera como 1.1.1 (PATCH) y no 1.2.0 (MINOR) porque solo corrige un fallo manteniendo la compatibilidad, sin añadir funcionalidades nuevas. Con blue-green habríamos probado la 1.1.0 en un entorno paralelo idéntico antes de desviar el tráfico sin cortes, y con canary el fallo solo habría afectado primero a un pequeño porcentaje de usuarios.
5. ¿Qué diferencia hay entre package.json y package-lock.json?
¿Qué cambió entre desarrollo y producción sin tocar el código?
¿Qué aportarían PM2 y Nginx?
Mientras package.json define los scripts y los rangos de versiones permitidos (^), package-lock.json fija las versiones exactas instaladas para reproducir el mismo entorno con npm ci. Entre desarrollo y producción no se tocó el código, sino que cambiaron las variables de entorno (PORT y NODE_ENV) y las dependencias (--omit=dev), haciendo que en producción Express oculte las trazas internas de error al cliente. En un servidor real, PM2 reiniciaría la API automáticamente si fallase y Nginx actuaría como proxy inverso para gestionar HTTPS, archivos estáticos y reparto de carga.
6. ¿Tu pipeline hace distribución o implementación continua? ¿Por qué?
¿Qué habría que añadir para pasar de una a otra?
Mi pipeline realiza distribución continua (Continuous Delivery), no implementación continua. Esto ocurre porque GitHub Actions compila, ejecuta las pruebas y deja el artefacto carta-war validado y listo, pero el paso final a Tomcat sigue haciéndose de forma manual. Para pasar a implementación continua habría que añadir en el job entrega un paso automático que suba y despliegue el WAR en el servidor cuando la rama main pase todas las comprobaciones.