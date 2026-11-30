# Proyecto_Arquitecturas_de_Software
Repositorio oficial del equipo para las entregas del proyecto de la asignatura Arquitecturas de Software.

## Miembros del equipo

<table border="1">
  <tr>
    <td align="center"><img src="imagenes/foto_valeria.jpeg" alt="Valeria" width="150"/></td>
    <td align="center"><img src="imagenes/foto_fabio.jpeg" alt="Fabio" width="150"/></td>
    <td align="center"><img src="imagenes/foto_said.jpeg" alt="Said" width="150"/></td>
    <td align="center"><img src="imagenes/foto_ramon.jpeg" alt="Ramón" width="150"/></td>
  </tr>
  <tr>
    <td align="center"><b>Couoh Concha Valeria Fernanda</b></td>
    <td align="center"><b>Gonzalez Alcocer Fabio Leonardo</b></td>
    <td align="center"><b>Gonzalez Chablé Said Alfredo</b></td>
    <td align="center"><b>Pacheco Pacheco Ramón Alonso</b></td>
  </tr>
</table>

## Documentación

- [Etapa 1. Definición del proyecto y acuerdos de trabajo](docs/01-definicion-proyecto.md): alcance del Gestor de Productos, requisitos, arquitectura prevista, responsabilidades y convenciones del equipo.
- [Entorno de desarrollo](docs/02-entorno-desarrollo.md): versiones, conexión local a MySQL y ejecución con Maven e IntelliJ IDEA.
- [Javadoc del Gestor de Productos](docs/javadoc/index.html). Para consultarlo con navegación y búsqueda, abre el archivo local en un navegador.

## Instalar y ejecutar

Usa JDK 17 y MySQL Server 8.4.13. El proyecto usa Spring Boot 4.2.0 y el Maven Wrapper descarga Maven 3.9.16 en el primer uso. Ejecuta los comandos desde la raíz del repositorio, donde están `pom.xml` y `mvnw`.

1. Inicia MySQL y abre la conexión al servidor en MySQL Workbench. En **File → Open SQL Script**, abre [00-crear-base.sql](sql/00-crear-base.sql) y ejecuta todo el archivo con el botón del rayo. Repite el paso con [01-crear-tabla-productos.sql](sql/01-crear-tabla-productos.sql). El primero crea `gestor_productos` y el segundo crea `productos`. La aplicación tiene `ddl-auto=none` y necesita ambos antes del arranque.
2. Copia la plantilla de conexión en la raíz. Usa el comando de tu sistema.

   ```text
   # macOS
   cp application-local.properties.example application-local.properties

   # Windows PowerShell
   Copy-Item application-local.properties.example application-local.properties
   ```

3. En `application-local.properties`, configura `spring.datasource.username` y `spring.datasource.password` con tu cuenta de MySQL. Ajusta el host o puerto de `spring.datasource.url` si tu servidor usa otros valores. Ese archivo es personal y Git lo ignora.
4. Con MySQL en ejecución, inicia la aplicación.

   ```text
   # macOS
   ./mvnw spring-boot:run

   # Windows PowerShell
   .\mvnw.cmd spring-boot:run
   ```

   En IntelliJ IDEA también puedes abrir la raíz como proyecto Maven, seleccionar JDK 17 y ejecutar `GestorProductosApplication.main` con la raíz como directorio de trabajo.
5. Abre [el catálogo local](http://localhost:8080/productos). En una instalación vacía aparece **No hay productos registrados**. Para detener el servidor, presiona `Ctrl+C` en la terminal o **Stop** en IntelliJ.

La [guía de entorno](docs/02-entorno-desarrollo.md) incluye la comprobación de la tabla, los permisos del usuario y la ejecución de las pruebas.

## Regenerar el Javadoc

Desde la raíz y con JDK 17, ejecuta el bloque de tu sistema después de cambiar el código o sus comentarios. Maven genera la API de `src/main/java` en `target/reports/apidocs/`. La copia sincroniza la carpeta publicada, incluidos los recursos de navegación, y retira las páginas antiguas. La generación funciona con MySQL detenido.

```text
# macOS
./mvnw clean javadoc:javadoc && rsync -a --delete target/reports/apidocs/ docs/javadoc/

# Windows PowerShell
.\mvnw.cmd clean javadoc:javadoc
if ($LASTEXITCODE -eq 0) { robocopy target\reports\apidocs docs\javadoc /MIR }
```

En `robocopy`, los códigos del 0 al 7 indican que la copia terminó sin fallos. Abre [docs/javadoc/index.html](docs/javadoc/index.html), entra a un paquete y selecciona una clase para revisar sus constructores y métodos. Incluye en la rama los cambios de `docs/javadoc/`.
