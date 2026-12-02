# Plan de despliegue carta 1.1.0

## 1. Planificación
- **Qué cambia:** Se añade un nuevo producto (`Bocadillo`) al modelo `Carta.java` y se actualiza la versión en `pom.xml` de `1.0.0` a `1.1.0` (versión `MINOR` al ser una mejora compatible).
- **Día y hora, y por qué:** Un día laborable a las **16:30** (dentro del horario de apertura de 7:30 a 21:00, pero fuera de la hora punta de 8:00 a 11:00). Así hay pocos usuarios conectados durante el corte y el responsable sigue activo para intervenir si ocurre algún problema.
- **Quién supervisa y puede arreglarlo:** El responsable del despliegue (el propio desarrollador a cargo de la práctica) con acceso al repositorio Git, a los artefactos y al servidor Tomcat.

## 2. Desarrollo (en qué entorno se hace el cambio)
- El cambio se realiza únicamente en el **entorno local** (carpeta `carta-java` del proyecto en VS Code), sin editar nunca archivos directamente dentro de `C:\tomcat\webapps`.

## 3. Pruebas (qué se comprueba antes de producción)
- Antes de publicar, se ejecuta `mvn test` (y `mvn clean package`) en local para comprobar que todas las pruebas unitarias de JUnit pasan en verde, que el proyecto compila sin errores y que se genera el archivo `target/carta.war`.

## 4. Despliegue
- **Estrategia elegida y qué efecto tiene en los usuarios:** Estrategia **recreate** (sustitución directa del `.war` antiguo por el nuevo). Provoca un breve corte de servicio de unos segundos mientras Tomcat detiene la `1.0.0` y despliega la `1.1.0`, durante el cual las peticiones devuelven un 404 y se reinicia en memoria el contador de visitas del servlet.
- **Pasos:**
  1. Empaquetar la nueva versión desde `carta-java` con `mvn clean package`.
  2. Archivar el paquete en `artefactos/carta-1.1.0.war`, registrar el commit y crear la etiqueta `git tag v1.1.0`.
  3. Desplegar en producción copiando el WAR: `cp target/carta.war C:/tomcat/webapps/carta.war`.

## 5. Supervisión (qué se revisa justo después)
- Se revisa la consola de Tomcat (Terminal A) para verificar que aparece `destroy()` de la versión anterior y `init() version 1.1.0` sin errores, y se entra en `http://localhost:8080/carta/productos` para comprobar en el navegador que se muestran todos los productos con su precio correcto y el pie de página con `Versión 1.1.0`.

## Rollback
- **Qué situación lo activa:** Detectar un fallo funcional o de configuración tras publicar en producción (como un precio erróneo en la carta o un error al cargar la vista).
- **Qué artefacto se restaura y cómo:** Se restaura el artefacto previo verificado (`artefactos/carta-1.0.0.war`) sin recompilar, ejecutando `cp ../artefactos/carta-1.0.0.war C:/tomcat/webapps/carta.war` y confirmando en la consola de Tomcat y en el navegador que vuelve a responder la `1.0.0`.