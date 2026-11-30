# Entorno de desarrollo

## 1. Versiones y proyecto

| Elemento | Versión acordada |
| --- | --- |
| Java | JDK 17; comprobación local con Temurin 17.0.19 |
| Spring Boot | 4.2.0 |
| Maven | 3.9.16, mediante Maven Wrapper |
| MySQL | 8.4.13, rama 8.4 LTS |

El proyecto se generó con Spring Initializr, usando Maven, Java y empaquetado JAR. El paquete raíz es `com.equipo.gestorproductos` y el identificador Maven es `com.equipo:gestor-productos`.

Cada integrante necesita JDK 17 y MySQL. Maven Wrapper (`mvnw` y `mvnw.cmd`) descarga y utiliza la versión de Maven fijada en `.mvn/wrapper/maven-wrapper.properties`; no instala Java. La primera ejecución requiere conexión a internet.

## 2. Dependencias

El archivo `pom.xml` define las dependencias y la construcción. Su elemento `parent` fija Spring Boot 4.2.0 y administra las versiones compatibles de las bibliotecas.

Un *starter* reúne las bibliotecas necesarias para una función. Se incluyen:

| Dependencia | Finalidad |
| --- | --- |
| `spring-boot-starter-webmvc` | Controladores Spring MVC y servidor Tomcat integrado. |
| `spring-boot-starter-thymeleaf` | Generación de vistas HTML con datos de Java. |
| `spring-boot-starter-data-jpa` | Entidades, repositorios y persistencia mediante Hibernate. |
| `spring-boot-starter-validation` | Validación declarativa de datos. |
| `mysql-connector-j` | Conexión JDBC con MySQL; se utiliza durante la ejecución (`runtime`). |
| Starters de prueba de JPA, Thymeleaf, Validation y MVC | Herramientas de comprobación; se utilizan únicamente en pruebas (`test`). |

## 3. Preparar MySQL

Instala MySQL Server 8.4.13 e inicia el servicio. Si usas WampServer, selecciona la conexión de MySQL en Workbench y comprueba el servidor y el puerto con `SELECT VERSION(), @@port;`.

1. Abre la conexión en MySQL Workbench con una cuenta que tenga permiso para crear la base y la tabla.
2. En **File → Open SQL Script**, abre [sql/00-crear-base.sql](../sql/00-crear-base.sql). Sin seleccionar texto, pulsa el rayo para ejecutar todo el archivo. Esto crea la base `gestor_productos`.
3. En la misma conexión, abre y ejecuta [sql/01-crear-tabla-productos.sql](../sql/01-crear-tabla-productos.sql) del mismo modo. El script selecciona la base y crea la tabla `productos`. Hibernate tiene `ddl-auto=none`, así que ambos scripts deben ejecutarse antes de iniciar la aplicación.
4. En una pestaña SQL de Workbench, ejecuta la consulta siguiente. Si la instalación es nueva, el resultado debe ser una cuadrícula vacía con las columnas `id`, `nombre` y `precio`. Si ya existen productos, se mostrarán las filas guardadas.

```sql
SELECT id, nombre, precio FROM gestor_productos.productos ORDER BY id;
```

### Configurar la conexión de la aplicación

Desde la raíz del repositorio (la carpeta que contiene `pom.xml`), crea tu archivo local a partir de la plantilla.

```text
# macOS
cp application-local.properties.example application-local.properties

# Windows PowerShell
Copy-Item application-local.properties.example application-local.properties
```

Edita `application-local.properties`. En `spring.datasource.url`, conserva el nombre de la base y ajusta el servidor o puerto si difiere de `jdbc:mysql://localhost:3306/gestor_productos`. En `spring.datasource.username` y `spring.datasource.password`, escribe los datos de una cuenta local con permisos de consulta, inserción, actualización y borrado sobre `gestor_productos.productos`. Git ignora este archivo. Conserva los marcadores de ejemplo en la plantilla compartida.

También se puede configurar la conexión mediante `DB_URL`, `DB_USERNAME` y `DB_PASSWORD`, sin crear el archivo personal. Si existe el archivo, sus propiedades de conexión tienen prioridad sobre esas alternativas.

## 4. Configuración de Spring

`src/main/resources/application.properties` contiene la configuración común:

| Propiedad | Función |
| --- | --- |
| `spring.application.name` | Nombre de la aplicación. |
| `spring.config.import` | Carga el archivo personal si existe; `optional:` permite que el archivo esté ausente. La conexión válida con MySQL sigue siendo necesaria. |
| `spring.datasource.url` | Dirección JDBC del servidor y nombre de la base. |
| `spring.datasource.username` / `password` | Datos del usuario con el que se establece la conexión. |
| `spring.jpa.hibernate.ddl-auto=none` | Impide que Hibernate cree o modifique automáticamente las tablas. |
| `spring.jpa.open-in-view=false` | Evita mantener el acceso JPA abierto durante la generación de las vistas. El servicio prepara los datos que usará la vista. |

Las expresiones `${VARIABLE:valor}` leen una variable de entorno y usan el valor indicado después de `:` si está ausente.

## 5. Ejecutar y comprobar

Desde la raíz del repositorio, comprueba que el Wrapper utiliza Maven 3.9.16 con Java 17.

```text
# macOS
./mvnw -version

# Windows PowerShell
.\mvnw.cmd -version
```

Con MySQL iniciado, la tabla creada y la conexión configurada, ejecuta las pruebas desde esa carpeta.

```text
# macOS
./mvnw clean verify

# Windows PowerShell
.\mvnw.cmd clean verify
```

Maven compila, ejecuta las pruebas y genera el JAR en `target/`. La prueba de conexión comprueba que se esté usando MySQL con la base `gestor_productos`. La prueba de integración del servicio crea sus propios productos, comprueba la reversión del borrado múltiple y limpia los registros de prueba.

Para iniciar el servidor desde la misma carpeta, ejecuta el comando de tu sistema.

```text
# macOS
./mvnw spring-boot:run

# Windows PowerShell
.\mvnw.cmd spring-boot:run
```

Cuando aparezca `Started GestorProductosApplication`, abre [el catálogo](http://localhost:8080/productos). Con la tabla vacía debe aparecer **No hay productos registrados** y el botón para crear un producto. La raíz `/` también redirige al listado. Detén el servidor con `Ctrl+C`.

## 6. Consultar la API Java

Abre [el índice de Javadoc](javadoc/index.html) desde la copia local. El [README](../README.md#regenerar-el-javadoc) contiene los comandos para regenerar la documentación de `src/main/java` en macOS y Windows PowerShell.

## Referencias

- [Requisitos de Spring Boot](https://docs.spring.io/spring-boot/system-requirements.html).
- [Organización del código](https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html).
- [Maven Wrapper](https://maven.apache.org/tools/wrapper/).
- [Manual de MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/).
