# Diseño descriptivo del Gestor de Productos

**Asignatura:** Arquitecturas de Software

**Equipo:** Couoh Concha Valeria Fernanda, Gonzalez Alcocer Fabio Leonardo, Gonzalez Chablé Said Alfredo y Pacheco Pacheco Ramón Alonso.

El Gestor de Productos es una aplicación web local que permite consultar, crear, editar y eliminar productos almacenados en MySQL. El documento relaciona las acciones del usuario con las interfaces web, los servicios de negocio y las operaciones de persistencia.

## Índice

- [1. Descripción de funcionalidades](#1-descripción-de-funcionalidades)
    - [1.1. Objetivo](#11-objetivo)
    - [1.2. Alcance](#12-alcance)
    - [1.3. Requisitos funcionales](#13-requisitos-funcionales)
    - [1.4. Reglas del producto](#14-reglas-del-producto)
    - [1.5. Diagrama de casos de uso](#15-diagrama-de-casos-de-uso)
    - [1.6. Descripción de los casos de uso y resultados esperados](#16-descripción-de-los-casos-de-uso-y-resultados-esperados)
- [2. Diseño de pantallas](#2-diseño-de-pantallas)
    - [2.1. Listado de productos](#21-listado-de-productos)
    - [2.2. Formulario en modo creación](#22-formulario-en-modo-creación)
    - [2.3. Formulario en modo edición](#23-formulario-en-modo-edición)
    - [2.4. Confirmaciones, mensajes y estados de error](#24-confirmaciones-mensajes-y-estados-de-error)
- [3. Arquitectura](#3-arquitectura)
    - [3.1. Organización por capas y MVC](#31-organización-por-capas-y-mvc)
    - [3.2. Justificación de las decisiones arquitectónicas](#32-justificación-de-las-decisiones-arquitectónicas)
    - [3.3. Relaciones y comunicación entre las partes](#33-relaciones-y-comunicación-entre-las-partes)
- [4. Descripción de componentes](#4-descripción-de-componentes)
    - [4.1. Presentación web](#41-presentación-web)
    - [4.2. Gestión de productos](#42-gestión-de-productos)
    - [4.3. Persistencia de productos](#43-persistencia-de-productos)
    - [4.4. Diagrama general de componentes](#44-diagrama-general-de-componentes)
- [5. Estructura del proyecto](#5-estructura-del-proyecto)
    - [5.1. Árbol de paquetes y archivos](#51-árbol-de-paquetes-y-archivos)
    - [5.2. Correspondencia entre archivos y componentes](#52-correspondencia-entre-archivos-y-componentes)
- [6. Descripción de clases e interfaces Java](#6-descripción-de-clases-e-interfaces-java)
    - [6.1. Descripción individual de clases e interfaces](#61-descripción-individual-de-clases-e-interfaces)
    - [6.2. Diagrama general de clases](#62-diagrama-general-de-clases)
- [7. Diseño de datos](#7-diseño-de-datos)
    - [7.1. Base de datos y tabla productos](#71-base-de-datos-y-tabla-productos)
    - [7.2. Diccionario de datos y restricciones](#72-diccionario-de-datos-y-restricciones)
    - [7.3. Correspondencia entre la tabla y la entidad Producto](#73-correspondencia-entre-la-tabla-y-la-entidad-producto)
- [8. Descripción de secuencias](#8-descripción-de-secuencias)
    - [8.1. Secuencia de cada caso de uso principal](#81-secuencia-de-cada-caso-de-uso-principal)
        - [8.1.1. Consultar productos](#811-consultar-productos)
        - [8.1.2. Crear producto](#812-crear-producto)
        - [8.1.3. Editar producto](#813-editar-producto)
        - [8.1.4. Eliminar producto](#814-eliminar-producto)
        - [8.1.5. Eliminar seleccionados](#815-eliminar-seleccionados)
- [9. Despliegue y ejecución](#9-despliegue-y-ejecución)
    - [9.1. Entorno y requisitos de ejecución](#91-entorno-y-requisitos-de-ejecución)
    - [9.2. Preparación de la base de datos y configuración local](#92-preparación-de-la-base-de-datos-y-configuración-local)
    - [9.3. Inicio y comprobación de la aplicación](#93-inicio-y-comprobación-de-la-aplicación)
- [10. Demostración del sistema](#10-demostración-del-sistema)
    - [10.1. Escenarios de demostración](#101-escenarios-de-demostración)
    - [10.2. Enlace al video de ejecución](#102-enlace-al-video-de-ejecución)
- [Anexo A. Glosario y abreviaturas](#anexo-a-glosario-y-abreviaturas)

## 1. Descripción de funcionalidades

### 1.1. Objetivo

El usuario administra un catálogo de productos desde el navegador. Cada cambio confirmado se guarda en MySQL y se refleja en el listado.

### 1.2. Alcance

La aplicación contiene un módulo CRUD con un solo actor, el usuario del catálogo. Cada producto tiene identificador, nombre y precio. El listado muestra todos los productos por ID ascendente. La gestión de cuentas, ventas, existencias, búsqueda por nombre y paginación quedan fuera del alcance.

### 1.3. Requisitos funcionales

| ID | Funcionalidad | Comportamiento |
| --- | --- | --- |
| RF-01 | Consultar productos | La tabla muestra ID, nombre y precio. |
| RF-02 | Crear producto | «Nuevo producto» abre un formulario para capturar nombre y precio. MySQL asigna el ID. |
| RF-03 | Editar producto | «Editar» carga los datos de la fila y permite modificarlos conservando el ID. |
| RF-04 | Eliminar producto | La opción de una fila solicita confirmación antes de enviar el borrado. |
| RF-05 | Eliminar seleccionados | Las casillas de fila determinan qué productos se eliminan al confirmar. |
| RF-06 | Seleccionar o desmarcar todos | La casilla del encabezado cambia el estado de todas las filas. |
| RF-07 | Eliminar todos | Se seleccionan todas las filas y se confirma mediante «Eliminar seleccionados». |

### 1.4. Reglas del producto

| Campo | Regla |
| --- | --- |
| ID | Clave única generada por MySQL. El usuario no la captura ni la modifica. |
| Nombre | Obligatorio, de 1 a 100 caracteres después de recortar los espacios exteriores. Se permiten nombres repetidos. |
| Precio | Obligatorio, de 0 a 99999999.99, con un máximo de dos decimales. Se muestra en pesos mexicanos (MXN) con dos decimales. |

El servidor valida los datos. Un precio con más de dos decimales se rechaza sin redondearlo. Si el formulario contiene errores, la vista conserva la captura. El guardado y las eliminaciones correctas redirigen al listado con un mensaje. El borrado múltiple procesa cada ID una vez y utiliza una sola transacción. Si falta un producto o falla la persistencia, la operación no deja un borrado parcial.

### 1.5. Diagrama de casos de uso

![Diagrama de casos de uso del Gestor de Productos](diagramas/CasosdeUso_GestordeProductos.png)

**Figura 1.5.** El usuario realiza las operaciones sobre el catálogo. CU-07 combina la selección total con la eliminación de los seleccionados.

### 1.6. Descripción de los casos de uso y resultados esperados

| Caso | Precondición y recorrido principal | Alternativas y resultado |
| --- | --- | --- |
| CU-01. Consultar productos (RF-01) | Con la aplicación en ejecución, el usuario abre el catálogo. El sistema consulta los registros y muestra las filas por ID ascendente. | Una tabla vacía muestra «No hay productos registrados» y permite crear. Un fallo de lectura devuelve una página de error HTTP 503. |
| CU-02. Crear producto (RF-02) | Desde el listado, el usuario abre «Nuevo producto», captura nombre y precio y guarda. El producto aparece con su ID generado. | Cancelar vuelve al listado. Un dato inválido o un fallo de guardado conserva la captura en el formulario. |
| CU-03. Editar producto (RF-03) | El usuario abre «Editar» en una fila, modifica el nombre o el precio y guarda. El producto conserva su ID. | Cancelar conserva los datos anteriores. Si falta el registro al abrir o guardar, se regresa al listado con el ID faltante. Los errores de captura se muestran en el formulario. |
| CU-04. Eliminar producto (RF-04) | Desde una fila, el usuario pulsa «Eliminar» y confirma. El producto desaparece y el listado muestra el resultado. | Cancelar cierra el diálogo. Un producto inexistente o un fallo de persistencia produce un aviso de error. |
| CU-05. Eliminar seleccionados (RF-05) | El usuario marca una o más filas, pulsa «Eliminar seleccionados» y confirma. Se eliminan los productos de la selección. | Sin selección aparece «Selecciona al menos un producto». Cancelar conserva la selección. Ante un ID faltante o un fallo, no hay eliminación parcial. |
| CU-06. Seleccionar o desmarcar todos (RF-06) | Con filas en el listado, el usuario pulsa la casilla del encabezado. Todas las filas quedan marcadas o desmarcadas. | Una selección parcial se indica con el estado indeterminado. Con el catálogo vacío la casilla del encabezado queda deshabilitada. |
| CU-07. Eliminar todos (RF-07) | El usuario marca todas las filas y confirma «Eliminar seleccionados». Si la operación termina correctamente y no se añaden otros registros, el listado queda vacío. | Cancelar conserva los registros. Ante error se aplican las reglas de CU-05. |

## 2. Diseño de pantallas

La aplicación presenta un catálogo de productos mediante una interfaz web en español. Se utilizan fondo claro, tipografía legible, bordes discretos y una distribución uniforme. Todas las pantallas comparten una barra superior con el nombre de la aplicación y el enlace Productos. Las acciones de guardado y creación se identifican en azul; las de eliminación, en rojo y acompañadas de texto. Los mensajes incluyen texto explicativo, de modo que su significado no dependa exclusivamente del color.

El diseño contiene dos plantillas: un listado y un formulario compartido con modos de creación y edición. No se incorporan cuentas, ventas, existencias, búsqueda ni paginación. Los campos del producto son exclusivamente ID, nombre y precio. Los ejemplos de las imágenes no representan registros que deban insertarse en la base.

Las figuras se incluyen en formato PNG. Las maquetas se han preparado en un lienzo de 1280 × 720; sus PNG tienen 1920 × 1080 píxeles, salvo la figura 2.4a, que es una composición de recortes. El tamaño es una referencia visual y no fija una resolución obligatoria para la implementación web.

### 2.1. Listado de productos

**Acceso:** `GET /` redirige a `/productos`; `GET /productos` muestra el listado (IW-01). El controlador solicita `ProductoService.listar()` y entrega la colección en el atributo `productos` de la vista `productos/listado`.

La tabla muestra los productos por ID ascendente. Cada fila incluye una casilla de selección, ID, nombre, precio y las acciones **Editar** y **Eliminar**. Los precios se muestran en pesos mexicanos con dos decimales. El listado recibe una colección vacía cuando no existan registros, nunca `null`.

![Listado de productos con dos filas seleccionadas](diseno/aportes/imagenes/gui/2-1-listado.png)

**Figura 2.1.** Listado con selección parcial: se han marcado los productos con ID 1 y 3 y la casilla superior muestra el estado indeterminado. Las acciones individuales permanecen disponibles.

| Elemento | Comportamiento |
| --- | --- |
| Nuevo producto | Abre `GET /productos/nuevo`. Se mantiene disponible cuando el listado está vacío. |
| Casilla de fila | Marca o desmarca ese producto. Su valor enviado es el ID y su nombre de campo es `ids`. |
| Casilla del encabezado | Marca o desmarca todos los productos del listado. Se muestra marcada cuando estén todos seleccionados e indeterminada cuando la selección sea parcial. |
| Eliminar seleccionados | Solicita confirmación y, al aceptar, envía los valores repetidos `ids` a `POST /productos/eliminar-seleccionados`. |
| Editar | Abre `GET /productos/{id}/editar` para precargar el formulario. |
| Eliminar | Solicita confirmación y, al aceptar, envía `POST /productos/{id}/eliminar`. |
| Cantidad seleccionada | Se muestra junto a los botones superiores cuando hay filas marcadas, como referencia visual; no añade un campo al producto ni modifica el contrato web. |

**Selección completa.** Al marcar la casilla del encabezado quedan marcadas todas las filas. Eliminar todos utiliza el mismo botón y la misma ruta que eliminar una selección parcial; no existe una operación de borrado total independiente.

**Listado vacío.** Se muestra la tabla sin filas con el mensaje «No hay productos registrados» y permanece disponible **Nuevo producto**. El botón **Eliminar seleccionados** sigue visible: sin productos marcados no envía nada y comunica «Selecciona al menos un producto».

La selección se realiza en el navegador y no envía solicitudes al servicio hasta confirmar la eliminación. El servidor continúa protegiendo cualquier solicitud que llegue sin IDs.

### 2.2. Formulario en modo creación

**Acceso:** `GET /productos/nuevo` (IW-02). El controlador prepara un `Producto` nuevo con ID nulo y `modo="crear"`. La vista es `productos/formulario` y el envío se realiza mediante `POST /productos`.

![Formulario de creación de un producto](diseno/aportes/imagenes/gui/2-2-formulario-creacion.png)

**Figura 2.2.** Formulario vacío en modo creación. El nombre y el precio son los únicos datos de producto que se capturan.

| Elemento | Regla y comportamiento |
| --- | --- |
| Nombre | Campo `nombre`, obligatorio. Se admiten entre 1 y 100 caracteres después de recortar los espacios exteriores. Se permiten nombres repetidos. |
| Precio | Campo `precio`, obligatorio; entre 0 y 99999999.99, con un máximo de dos decimales. Se indica que debe utilizarse punto decimal, por ejemplo `189.50`. |
| ID | Campo de solo lectura que informa que se asigna al guardar; el formulario no permite capturarlo. |
| Guardar producto | Tras validar, el controlador llama a `crear(nombre, precio)`. |
| Cancelar / Volver al listado | Abre `GET /productos` sin enviar una operación de guardado. |

El formulario compartido de creación y edición usa `novalidate`, por lo que el navegador permite enviar los valores capturados sin ejecutar su validación nativa. En el servidor, Spring MVC convierte el precio a `BigDecimal` y `ProductoController` valida el nombre y el precio. Si hay errores, se devuelve el formulario en el mismo modo, con los mensajes junto a los campos y los datos capturados, incluso si el precio contiene texto como `doce`. Se aceptan `10.5` y `10.50`; se rechaza `10.500` porque supera los dos decimales permitidos.

Si el guardado termina correctamente, se redirige a `/productos` y se muestra «Producto creado correctamente» mediante `mensajeExito` flash. Si hay errores de conversión, validación o reglas del servicio, o si falla la persistencia, se muestra el mismo formulario en modo creación conservando los valores capturados.

### 2.3. Formulario en modo edición

**Acceso:** `GET /productos/{id}/editar` (IW-03). El controlador llama a `obtenerPorId(id)` y envía a `productos/formulario` el atributo `producto` con sus datos actuales y `modo="editar"`.

![Formulario de edición del producto con ID 2](diseno/aportes/imagenes/gui/2-3-formulario-edicion.png)

**Figura 2.3.** Formulario precargado del producto ID 2: «Mouse óptico», con precio de 189.50 MXN. El ID se muestra como referencia de solo lectura.

El formulario comparte la distribución del modo creación y permite modificar exclusivamente nombre y precio. El ID utilizado para actualizar procede de la ruta `POST /productos/{id}`, no de un campo editable.

| Acción | Resultado esperado |
| --- | --- |
| Guardar cambios | Validar y llamar a `actualizar(id, nombre, precio)`, conservando el ID. Con éxito, redirigir al listado con «Producto actualizado correctamente». |
| Cancelar / Volver al listado | Regresar al listado sin modificar los datos almacenados. |
| Error de formulario o de guardado | Conservar el mismo modo, la referencia al ID y todos los valores rechazados. |
| Producto inexistente | Atender `ProductoNoEncontradoException` y redirigir al listado con el mensaje acordado. |

### 2.4. Confirmaciones, mensajes y estados de error

![Confirmación, mensaje de éxito, advertencia y error](diseno/aportes/imagenes/gui/2-4-estados-y-mensajes.png)

**Figura 2.4a.** Recortes de los estados principales: (a) confirmación de eliminación, (b) mensaje de éxito, (c) advertencia por selección vacía y (d) error por producto inexistente.

#### Confirmación y cancelación de eliminaciones

Antes de enviar una eliminación se muestra un diálogo con la acción solicitada y los productos afectados. **Cancelar** cierra el diálogo sin enviar el POST y conserva los registros y la selección. La interfaz espera el resultado del servidor antes de presentar éxito o retirar los registros del listado.

| Variante | Texto del diálogo | Botón de confirmación | Ruta |
| --- | --- | --- | --- |
| Individual | «¿Deseas eliminar este producto?» y «Mouse óptico (ID 2)». | Eliminar producto | `POST /productos/{id}/eliminar` |
| Selección parcial | «Se eliminarán 2 productos:» y la lista de nombres con su ID (figura 2.4a, recorte a). | Eliminar seleccionados | `POST /productos/eliminar-seleccionados` |
| Selección total | «Se eliminarán los 4 productos del listado.» | Eliminar seleccionados | `POST /productos/eliminar-seleccionados` |

#### Validación y conservación del formulario

El controlador comprueba la conversión de los campos y las restricciones de nombre y precio antes de invocar el servicio. `BindingResult` se coloca inmediatamente después del parámetro de formulario y se conserva al devolver la vista. La validación revisa el nombre sin espacios exteriores y el precio mediante `BigDecimal`, sin redondear ni usar `double`. Si un campo tiene un error de conversión, no se añade sobre él un error engañoso de campo vacío. Las reglas siguen protegidas también en `ProductoService`.

![Formulario de creación con errores de nombre y decimales](diseno/aportes/imagenes/gui/2-4-validacion-formulario.png)

**Figura 2.4b.** El nombre contiene solo espacios y el precio capturado es `12.345`. Se conservan las entradas y se explica el error; el precio no se transforma en `12.35`. El formulario permanece en modo creación.

#### Otros estados de error

| Estado | Qué se muestra |
| --- | --- |
| Precio no convertible al editar | Con el valor `doce` en el ID 2 se mantiene el formulario en modo edición, con el texto rechazado y «Escribe un precio válido usando punto decimal.». No se invoca el servicio. |
| Fallo de persistencia al crear o actualizar | El mismo formulario con los datos conservados y el mensaje general. No se afirma que el guardado haya ocurrido. |
| Fallo de persistencia al eliminar | Redirección al listado con el mensaje general como `mensajeError`; no se comunica éxito ni borrado parcial. |
| Fallo al consultar el listado o al abrir la edición | Respuesta HTTP 503 con una página HTML general: el mensaje general y el enlace **Volver al listado**. No hay redirección automática, para evitar un ciclo. |

El mensaje general es «No fue posible completar la operación. Inténtalo de nuevo». No se muestran consultas SQL, credenciales, trazas ni detalles internos. La página de la respuesta 503 es el cuerpo HTML de la respuesta; no añade una tercera plantilla al contrato compartido.

#### Mensajes y respuestas

Los mensajes de éxito se envían como atributos flash después de que el servicio termina correctamente y se redirige a `/productos`. Un formulario inválido se devuelve directamente, sin redirección, para conservar `BindingResult` y los valores rechazados.

| Situación | Mensaje o respuesta |
| --- | --- |
| Creación correcta | `mensajeExito`: «Producto creado correctamente». |
| Edición correcta | `mensajeExito`: «Producto actualizado correctamente». |
| Eliminación individual correcta | `mensajeExito`: «Producto eliminado correctamente». |
| Eliminación múltiple correcta | `mensajeExito`: «Productos seleccionados eliminados correctamente». |
| Listado vacío | «No hay productos registrados». |
| Eliminación sin selección | `mensajeError`: «Selecciona al menos un producto». |
| Producto inexistente | `mensajeError`: «No se encontró el producto con ID {id}». |
| Argumentos inválidos del servicio al guardar | Mismo formulario, mismo modo y mensaje comprensible incorporado a sus errores. |
| Argumentos inválidos al eliminar | Redirección al listado con `mensajeError`, sin comunicar éxito. |

#### Rutas, campos y datos de las vistas

| Acción | Ruta | Llamada a `ProductoService` | Resultado normal |
| --- | --- | --- | --- |
| Inicio | `GET /` | Ninguna | Redirección a `/productos`. |
| Consultar | `GET /productos` | `listar()` | Vista `productos/listado`. |
| Abrir creación | `GET /productos/nuevo` | Ninguna | Vista `productos/formulario`, modo `crear`. |
| Crear | `POST /productos` | `crear(nombre, precio)` | Redirección al listado con éxito. |
| Abrir edición | `GET /productos/{id}/editar` | `obtenerPorId(id)` | Vista `productos/formulario`, modo `editar`. |
| Actualizar | `POST /productos/{id}` | `actualizar(id, nombre, precio)` | Redirección al listado con éxito. |
| Eliminar uno | `POST /productos/{id}/eliminar` | `eliminar(id)` | Redirección al listado con éxito. |
| Eliminar selección | `POST /productos/eliminar-seleccionados` | `eliminarSeleccionados(ids)` | Redirección al listado con éxito. |

| Plantilla | Atributos del modelo |
| --- | --- |
| `productos/listado.html` | `productos: List<Producto>`; puede recibir `mensajeExito` o `mensajeError`. |
| `productos/formulario.html` | `producto: Producto`, `modo: "crear"` o `"editar"`; puede recibir `mensajeExito` o `mensajeError`. Los errores del objeto se mantienen mediante `BindingResult`. |

El formulario envía exclusivamente `nombre` y `precio` como datos editables. El ID de actualización procede de la ruta. El borrado múltiple envía varios valores bajo el nombre `ids`; una ausencia del parámetro se convierte en colección vacía. No se añaden rutas ni campos de producto al contrato acordado.

#### Correspondencia con los requisitos

| Requisito | Elementos del diseño que lo cubren |
| --- | --- |
| RF-01 Consultar | Apartado 2.1, listado y estado vacío. |
| RF-02 Crear | Apartado 2.2 y validación de 2.4. |
| RF-03 Editar | Apartado 2.3, conversión y conservación del formulario en 2.4. |
| RF-04 Eliminar uno | Acciones de fila y confirmación individual de 2.4. |
| RF-05 Eliminar seleccionados | Selección parcial, confirmación múltiple y rechazo de selección vacía. |
| RF-06 Seleccionar todos | Casilla superior con estados vacío, parcial y completo. |
| RF-07 Eliminar todos | Selección completa y misma operación de eliminación seleccionada. |

## 3. Arquitectura

### 3.1. Organización por capas y MVC

El sistema es una aplicación web organizada en tres capas: presentación, lógica de negocio y acceso a datos. Se ejecuta como una sola aplicación Spring Boot, conectada a MySQL.

| Capa | Elementos principales | Responsabilidad |
| --- | --- | --- |
| Presentación | ProductoController y plantillas Thymeleaf con HTML/CSS/JS | Recibir las acciones del usuario y mostrar los resultados. |
| Lógica de negocio | ProductoService | Aplicar las reglas y coordinar las operaciones y transacciones. |
| Acceso a datos | ProductoRepository, Spring Data JPA y MySQL Connector/J | Consultar, guardar y eliminar los productos almacenados en MySQL. |

La clase Producto representa los datos del catálogo y es utilizada por las distintas capas.

El manejo de errores se apoya en ProductoNoEncontradoException, lanzada por el servicio cuando un producto no exista, y ProductoExceptionHandler, que atiende esa excepción desde presentación para comunicar el problema al usuario.

La interacción web sigue el patrón Modelo–Vista–Controlador (MVC). El controlador recibe las solicitudes del navegador y solicita las operaciones al servicio. Las vistas Thymeleaf generan las páginas HTML con los datos proporcionados por el controlador. El modelo comprende los datos y las reglas de la aplicación, organizados mediante la entidad, el servicio y el repositorio.

### 3.2. Justificación de las decisiones arquitectónicas

La arquitectura por capas permite separar la presentación, la lógica de negocio y el acceso a datos. Cada parte tiene una responsabilidad definida, lo que facilita localizar errores, revisar cambios y distribuir el trabajo del equipo.

La lógica de negocio se concentra en ProductoService para que las operaciones apliquen las mismas reglas independientemente de la pantalla que las solicite. El acceso a MySQL queda concentrado en ProductoRepository, evitando que los controladores tengan que realizar operaciones de persistencia directamente.

El patrón MVC organiza la interacción web mediante la separación entre los datos de la aplicación, las vistas y los controladores. Esto permite modificar la presentación de las pantallas manteniendo las operaciones del catálogo en sus clases correspondientes.

Spring Boot facilita la configuración y ejecución del proyecto mediante un servidor web integrado. Spring MVC y Thymeleaf permiten atender las solicitudes y generar páginas HTML dentro de la misma aplicación, una solución adecuada para un catálogo basado en listados y formularios.

Spring Data JPA facilita las operaciones habituales de persistencia y la correspondencia entre los objetos Java y los registros de MySQL. Esta separación permite trabajar con los productos desde el servicio sin incluir allí los detalles de acceso a la base de datos.

El sistema se ejecuta como una sola aplicación conectada a una base de datos. Esta organización es proporcional al alcance del proyecto y simplifica su configuración, integración y ejecución local.

### 3.3. Relaciones y comunicación entre las partes

Las solicitudes que requieran consultar o modificar productos siguen este recorrido:

Navegador → ProductoController → ProductoService → ProductoRepository → MySQL

ProductoController recibe la solicitud y los datos enviados por el navegador. Después solicita la operación correspondiente a ProductoService, que aplica las reglas de negocio y utiliza ProductoRepository para acceder a los registros.

Los resultados regresan al controlador a través del servicio. Para mostrar una pantalla, el controlador proporciona los datos al modelo de la vista y Thymeleaf genera la página HTML que recibe el navegador. Cuando corresponda actualizar el listado tras una operación, el controlador realiza una redirección.

Las excepciones previstas se comunican desde la capa que las detecte y se atienden en presentación para generar una respuesta comprensible para el usuario.

## 4. Descripción de componentes

El sistema se divide en tres componentes lógicos: Presentación web, Gestión de productos y Persistencia de productos. Los tres forman parte de una sola aplicación.

En esta descripción, las interfaces de salida identifican los servicios ofrecidos por el componente y las interfaces de entrada los servicios que requiere de otros componentes.

Cada interfaz ofrecida tiene un identificador único: IW para Presentación web, IG para Gestión de productos e IP para Persistencia de productos. Estos identificadores se utilizan en la descripción de clases para relacionar las funciones con los servicios que implementan. Cuando otro componente requiera una interfaz, conserva el identificador de su proveedor.

### 4.1. Presentación web

**Nombre:** Presentación web.

**Descripción:** permite al usuario consultar y administrar los productos mediante el listado y los formularios. Recibe las solicitudes del navegador, solicita las operaciones de negocio y prepara las páginas y los mensajes de respuesta.

**Dependencias con otros componentes:** utiliza los servicios de Gestión de productos para consultar, crear, actualizar y eliminar registros.

**Interfaces de salida — servicios ofrecidos:**

| Identificador | Nombre | Descripción |
| --- | --- | --- |
| IW-01 | Consulta del catálogo | Muestra el listado de productos mediante `GET /productos`. |
| IW-02 | Registro de productos | Presenta el formulario de creación mediante `GET /productos/nuevo` y recibe los datos del nuevo producto mediante `POST /productos`. |
| IW-03 | Edición de productos | Presenta los datos actuales mediante `GET /productos/{id}/editar` y recibe las modificaciones mediante `POST /productos/{id}`. |
| IW-04 | Eliminación individual | Recibe y atiende la solicitud de eliminar un producto mediante `POST /productos/{id}/eliminar`. |
| IW-05 | Eliminación seleccionada | Recibe y atiende la solicitud de eliminar los productos seleccionados mediante `POST /productos/eliminar-seleccionados`. |

Estas interfaces se ofrecen mediante los métodos de `ProductoController`: `listar` para IW-01; `mostrarCreacion` y `crear` para IW-02; `mostrarEdicion` y `actualizar` para IW-03; `eliminar` para IW-04; y `eliminarSeleccionados` para IW-05.

Estas interfaces son utilizadas por el usuario a través del navegador, que envía las solicitudes HTTP y recibe las páginas y respuestas de la aplicación.

La ruta inicial `GET /` redirige a `/productos`. La selección de todos los registros se realiza en la pantalla y utiliza IW-05 para solicitar su eliminación.

**Interfaces de entrada — servicios requeridos:**

IG-01, IG-02, IG-03, IG-04, IG-05 e IG-06, ofrecidas por Gestión de productos mediante `ProductoService`. Sus nombres y descripciones se encuentran en el apartado 4.2.

**Artefactos:**

- `ProductoController.java` y `ProductoExceptionHandler.java`.
- Modelo compartido `Producto.java`.
- Plantillas `listado.html` y `formulario.html`.
- Recursos `estilos.css` y `productos.js`.
- `src/main/resources/messages.properties` contiene los mensajes en español que se muestran al validar el nombre y el precio, incluido el mensaje para un precio que no se puede convertir a número.
- Spring MVC y Thymeleaf.

### 4.2. Gestión de productos

**Nombre:** Gestión de productos.

**Descripción:** aplica las reglas del catálogo, comprueba la existencia de los productos y coordina las operaciones y transacciones. Proporciona sus resultados a Presentación web.

**Dependencias con otros componentes:** utiliza Persistencia de productos para consultar y modificar los registros almacenados.

**Interfaces de salida — servicios ofrecidos:**

| Identificador | Nombre | Descripción |
| --- | --- | --- |
| IG-01 | Listar productos | Obtiene el catálogo ordenado por identificador ascendente. Si no hay registros, devuelve una lista vacía. |
| IG-02 | Obtener producto por ID | Obtiene un producto mediante su identificador o comunica que no existe. |
| IG-03 | Crear producto | Registra un producto aplicando las reglas del catálogo y devuelve el producto guardado con su identificador generado. |
| IG-04 | Actualizar producto | Modifica un producto existente aplicando las reglas del catálogo y conservando su identificador. |
| IG-05 | Eliminar producto | Comprueba la existencia del producto y coordina su eliminación. |
| IG-06 | Eliminar productos seleccionados | Coordina la eliminación del conjunto solicitado dentro de una sola transacción, evitando un borrado parcial si ocurre un fallo. |

Estas interfaces se ofrecen mediante los métodos `listar`, `obtenerPorId`, `crear`, `actualizar`, `eliminar` y `eliminarSeleccionados` de `ProductoService`, respectivamente.

Las operaciones aplican las reglas definidas en la sección 1. Un producto inexistente se comunica mediante `ProductoNoEncontradoException`; los argumentos inválidos, mediante `IllegalArgumentException`.

**Interfaces de entrada — servicios requeridos:**

IP-01, IP-02, IP-03, IP-04, IP-05 e IP-06, ofrecidas por Persistencia de productos mediante `ProductoRepository`. Sus nombres y descripciones se encuentran en el apartado 4.3.

**Artefactos:**

- `ProductoService.java`.
- `ProductoNoEncontradoException.java`.
- Modelo compartido `Producto.java`.
- Soporte de transacciones de Spring.

### 4.3. Persistencia de productos

**Nombre:** Persistencia de productos.

**Descripción:** proporciona acceso a los registros de la tabla `productos`. Realiza las consultas, guardados y eliminaciones solicitados por Gestión de productos.

**Dependencias con otros componentes:** utiliza los servicios de almacenamiento de MySQL para consultar y modificar la tabla `productos`. La entidad `Producto` establece la correspondencia entre los objetos Java y los registros.

**Interfaces de salida — servicios ofrecidos:**

| Identificador | Nombre | Descripción |
| --- | --- | --- |
| IP-01 | Consultar productos ordenados | Recupera los registros con el orden solicitado mediante `findAll(Sort)`. |
| IP-02 | Buscar producto por ID | Busca un registro mediante `findById(Long)` y devuelve un resultado vacío cuando no exista. |
| IP-03 | Consultar productos por IDs | Recupera los registros existentes entre los identificadores recibidos mediante `findAllById(Iterable<Long>)`. |
| IP-04 | Guardar producto | Persiste un producto nuevo o modificado mediante `save(Producto)` y devuelve el producto guardado. |
| IP-05 | Eliminar producto persistido | Borra el registro recibido mediante `delete(Producto)`. |
| IP-06 | Eliminar conjunto de productos | Borra los registros recibidos mediante `deleteAll(Iterable<Producto>)`. |

Estas operaciones son heredadas por `ProductoRepository`, que extiende `JpaRepository<Producto, Long>`. Gestión de productos interpreta sus resultados y coordina las transacciones necesarias.

**Interfaces de entrada — servicios requeridos:**

| Nombre | Proveedor | Descripción |
| --- | --- | --- |
| Acceso a MySQL mediante JDBC | MySQL | Permite conectarse a la base `gestor_productos` y ejecutar consultas y modificaciones sobre la tabla `productos`, utilizando MySQL Connector/J. |

Esta interfaz corresponde a un servicio externo de almacenamiento, por lo que no utiliza los identificadores IW, IG o IP de los componentes propios.

**Artefactos:**

- `ProductoRepository.java`.
- Modelo compartido `Producto.java`.
- Spring Data JPA, Hibernate y MySQL Connector/J.
- `application.properties` y configuración local de conexión.
- Scripts SQL de creación de la base de datos y la tabla.

### 4.4. Diagrama general de componentes

El marco delimita los tres componentes del Gestor de Productos. Fuera de él, el navegador se comunica con Presentación web y MySQL proporciona el almacenamiento al que accede Persistencia de productos mediante JDBC. Las etiquetas IW, IG e IP agrupan las interfaces descritas en los apartados anteriores.

![Diagrama de componentes del Gestor de Productos](diagramas/diagrama-componentes.png)


## 5. Estructura del proyecto

### 5.1. Árbol de paquetes y archivos

El código Java se organiza bajo el paquete raíz `com.equipo.gestorproductos`. Las plantillas, los recursos estáticos y la configuración se ubican en `src/main/resources`.

El proyecto tiene la siguiente estructura.

```text
src/
└── main/
    ├── java/com/equipo/gestorproductos/
    │   ├── GestorProductosApplication.java
    │   ├── controller/
    │   │   └── ProductoController.java
    │   ├── service/
    │   │   └── ProductoService.java
    │   ├── repository/
    │   │   └── ProductoRepository.java
    │   ├── model/
    │   │   └── Producto.java
    │   └── exception/
    │       ├── ProductoNoEncontradoException.java
    │       └── ProductoExceptionHandler.java
    └── resources/
        ├── application.properties
        ├── messages.properties
        ├── templates/productos/
        │   ├── listado.html
        │   └── formulario.html
        └── static/
            ├── css/
            │   └── estilos.css
            └── js/
                └── productos.js
```


Los scripts de base de datos están en `sql/`. Las pruebas de arranque, presentación y servicio se encuentran en `src/test/java/com/equipo/gestorproductos/`.

La plantilla `formulario.html` se utiliza para crear y editar productos, ajustando el título, los datos y la acción del formulario según la operación.

### 5.2. Correspondencia entre archivos y componentes

| Componente | Archivos principales |
| --- | --- |
| Presentación web | `controller/ProductoController.java`, `exception/ProductoExceptionHandler.java`, las plantillas `listado.html` y `formulario.html`, los recursos `estilos.css` y `productos.js`, y los mensajes de validación en `messages.properties`. |
| Gestión de productos | `service/ProductoService.java` y `exception/ProductoNoEncontradoException.java`. |
| Persistencia de productos | `repository/ProductoRepository.java`, apoyado en el mapeo de `model/Producto.java`. |

`Producto.java` es el modelo compartido por las distintas capas. El paquete `exception` reúne la excepción de negocio y su manejador web, cada uno con la responsabilidad indicada en su componente.

`GestorProductosApplication.java` y `application.properties` proporcionan el arranque y la configuración general de la aplicación.

## 6. Descripción de clases e interfaces Java

### 6.1. Descripción individual de clases e interfaces

Las fichas indican el paquete, el componente, las dependencias, los atributos y las operaciones de cada clase o interfaz. IW, IG e IP remiten a los contratos del apartado 4.

#### ProductoController

| Dato | Definición |
| --- | --- |
| Tipo | Clase. |
| Paquete | `com.equipo.gestorproductos.controller` |
| Componente | Presentación web. |

Recibe las acciones del catálogo, prepara las vistas, convierte y valida la captura, consume `ProductoService` y comunica los resultados mediante formularios, mensajes o redirecciones. Las operaciones de negocio y de persistencia pertenecen al servicio y al repositorio. Se anota con `@Controller` e inyecta `ProductoService` mediante su constructor.

**Dependencias y relaciones**

| Clase o interfaz relacionada | Relación y propósito |
| --- | --- |
| `ProductoService` | Asociación dirigida mediante el atributo inyectado. Requiere `listar` (IG-01), `obtenerPorId` (IG-02), `crear` (IG-03), `actualizar` (IG-04), `eliminar` (IG-05) y `eliminarSeleccionados` (IG-06) de Gestión de productos. No usa el repositorio. |
| `Producto` | Dependencia de uso: es el producto que se muestra y se captura; solo `nombre` y `precio` son enlazables. |
| `ProductoNoEncontradoException` | Dependencia por propagación: la deja salir hacia `ProductoExceptionHandler`. |
| `Model`, `RedirectAttributes`, `BindingResult`, `WebDataBinder` | Dependencias de uso de Spring: datos de la vista, mensajes flash, errores del formulario y configuración del enlace. |
| `DataAccessException`, `TransactionException` | Dependencia por manejo de errores de persistencia: se atienden al guardar y al eliminar; en la consulta del listado y la carga de edición se propagan al manejador. |

**Atributos**

| Nombre | Tipo | Visibilidad | Valor inicial o asignación | Descripción |
| --- | --- | --- | --- | --- |
| `productoService` | `ProductoService` | `private final` | Inyectado mediante el constructor. | Colaborador que ejecuta las operaciones de gestión de productos. |
| `PRECIO_MAXIMO` | `BigDecimal` | `private static final` | `new BigDecimal("99999999.99")` | Límite superior del precio, sin aritmética de punto flotante. |
| `MENSAJE_ERROR_PERSISTENCIA` | `String` | `private static final` | `"No fue posible completar la operación. Inténtalo de nuevo"` | Mensaje general tras un fallo de persistencia atendido en el controlador. |
| `VOLVER_AL_LISTADO` | `String` | `private static final` | `"redirect:/productos"` | Destino que devuelve el controlador al redirigir al listado de productos. |

**Operaciones**

| Firma completa | Descripción | Componente e interfaz de salida |
| --- | --- | --- |
| `public ProductoController(ProductoService productoService)` | Inicializa el controlador con el servicio que Spring administra. | No aplica |
| `public void configurarFormulario(WebDataBinder binder)` | `@InitBinder("producto")`. Permite enlazar solo `nombre` y `precio` y registra `CustomNumberEditor(BigDecimal.class, true)`: el precio vacío queda nulo y se valida como obligatorio, y los textos inválidos quedan en `BindingResult`. El ID del cliente no se enlaza. | No aplica |
| `public String inicio()` | `@GetMapping("/")`. Devuelve `"redirect:/productos"`. | No aplica |
| `public String listar(Model model)` | `@GetMapping("/productos")`. Obtiene los productos con `ProductoService.listar()` (Gestión de productos · IG-01), los coloca en `productos` (ID ascendente o vacía) y devuelve `"productos/listado"`, conservando los mensajes flash. Un fallo de consulta no se convierte en listado vacío: se propaga al manejador. | Presentación web · IW-01 |
| `public String mostrarCreacion(Model model)` | `@GetMapping("/productos/nuevo")`. Prepara un `Producto` nuevo con ID nulo y `modo="crear"` y devuelve `"productos/formulario"`. No consume el servicio. | Presentación web · IW-02 |
| `public String crear(Producto producto, BindingResult resultado, Model model, RedirectAttributes atributosRedireccion)` | `@PostMapping("/productos")`; `producto` con `@ModelAttribute("producto")` y `resultado` inmediatamente después. Valida conversión y reglas y, si son correctas, llama a `ProductoService.crear(nombre, precio)` (IG-03). Con éxito envía `mensajeExito` y devuelve `"redirect:/productos"`. Con errores devuelve `"productos/formulario"` en modo `crear`, conservando valores y errores, sin invocar al servicio. `IllegalArgumentException` y los fallos de persistencia se atienden aquí y se muestran en el mismo formulario. | Presentación web · IW-02 |
| `public String mostrarEdicion(Long id, Model model, RedirectAttributes atributosRedireccion)` | `@GetMapping("/productos/{id}/editar")`; `id` con `@PathVariable`. Obtiene el producto con `obtenerPorId(id)` (IG-02), lo carga en `producto` con `modo="editar"` y devuelve `"productos/formulario"`. `IllegalArgumentException`: redirige al listado con `mensajeError`. `ProductoNoEncontradoException` y fallos de persistencia: se propagan al manejador. | Presentación web · IW-03 |
| `public String actualizar(Long id, Producto producto, BindingResult resultado, Model model, RedirectAttributes atributosRedireccion)` | `@PostMapping("/productos/{id}")`. El ID procede solo de la ruta. Valida y llama a `actualizar(id, nombre, precio)` (IG-04), que conserva el ID. Con éxito envía `mensajeExito` y redirige al listado. Con errores locales, `IllegalArgumentException` o fallo de persistencia devuelve el mismo formulario en modo `editar` con los valores capturados. `ProductoNoEncontradoException` se propaga al manejador; no se crea un producto sustituto. | Presentación web · IW-03 |
| `public String eliminar(Long id, RedirectAttributes atributosRedireccion)` | `@PostMapping("/productos/{id}/eliminar")`. Tras la confirmación en el navegador llama a `eliminar(id)` (IG-05). Con éxito envía `mensajeExito`. `IllegalArgumentException` y fallos de persistencia se atienden aquí con `mensajeError` y redirección al listado, sin comunicar éxito. `ProductoNoEncontradoException` se propaga al manejador. Devuelve `"redirect:/productos"`. | Presentación web · IW-04 |
| `public String eliminarSeleccionados(List<Long> ids, RedirectAttributes atributosRedireccion)` | `@PostMapping("/productos/eliminar-seleccionados")`; `ids` con `@RequestParam(name="ids", required=false)`: si falta, se pasa una lista vacía. Llama a `eliminarSeleccionados(ids)` (IG-06) en una sola operación; la selección parcial y la total usan este método. Con éxito envía `mensajeExito`. Una selección vacía (`IllegalArgumentException`) y los fallos de persistencia se atienden aquí con `mensajeError` y redirección; con la vacía se muestra «Selecciona al menos un producto». `ProductoNoEncontradoException` se propaga al manejador y no hay borrado parcial, pues la transacción pertenece al servicio. Devuelve `"redirect:/productos"`. | Presentación web · IW-05 |
| `private void validarFormulario(Producto producto, BindingResult resultado)` | Añade al resultado los errores de campo sin modificar los valores capturados: nombre obligatorio de 1 a 100 caracteres sin espacios exteriores; precio obligatorio, `>= 0`, `<= PRECIO_MAXIMO` y con máximo dos decimales. No redondea y conserva los errores de conversión existentes. | No aplica |
| `private String prepararFormulario(Producto producto, String modo, Model model)` | Coloca `producto` y `modo` (`"crear"` o `"editar"`) en el modelo y devuelve `"productos/formulario"`, conservando el objeto rechazado y su `BindingResult`. | No aplica |

Las reglas comunes son estas: los valores de ruta o de parámetro que no puedan convertirse a `Long` los rechaza Spring antes de invocar el método; ningún mensaje incluye detalles internos de una excepción; todos los métodos son declarados en la clase, y las operaciones heredadas de `Object` no intervienen en el contrato.

#### ProductoExceptionHandler

| Dato | Definición |
| --- | --- |
| Tipo | Clase. |
| Paquete | `com.equipo.gestorproductos.exception` |
| Componente | Presentación web. |

Convierte las excepciones previstas que salen de `ProductoController` en una redirección con el mensaje de producto inexistente o en una respuesta general de error de persistencia. Su ubicación en `exception` no lo convierte en parte de la lógica de negocio. Se anota con `@ControllerAdvice(assignableTypes = ProductoController.class)`.

**Dependencias y relaciones**

| Clase o interfaz relacionada | Relación y propósito |
| --- | --- |
| `ProductoController` | Dependencia de aplicación del consejo: delimita las operaciones web a las que se aplica el manejo de errores. |
| `ProductoNoEncontradoException` | Dependencia por excepción atendida: se obtiene de ella el mensaje de producto inexistente. |
| `RedirectAttributes` | Dependencia de uso: envía `mensajeError` como atributo flash al redirigir. |
| `DataAccessException`, `TransactionException` | Dependencia por excepción atendida: fallos de persistencia no tratados localmente. |
| `ResponseEntity<String>` | Dependencia de uso: devuelve estado HTTP, tipo de contenido y cuerpo HTML sin redirección automática. |

No inyecta `ProductoService` ni `ProductoRepository`, y no vuelve a consultar la base para construir la respuesta de error.

**Atributos**

| Nombre | Tipo | Visibilidad | Valor inicial o asignación | Descripción |
| --- | --- | --- | --- | --- |
| `MENSAJE_ERROR_PERSISTENCIA` | `String` | `private static final` | `"No fue posible completar la operación. Inténtalo de nuevo"` | Texto general de la respuesta; no incorpora el mensaje interno de una excepción de infraestructura. |

**Operaciones**

| Firma completa | Descripción | Componente e interfaz de salida |
| --- | --- | --- |
| `public ProductoExceptionHandler()` | Permite que Spring cree el componente; no tiene dependencias de persistencia. | No aplica |
| `public String manejarProductoNoEncontrado(ProductoNoEncontradoException excepcion, RedirectAttributes atributosRedireccion)` | `@ExceptionHandler(ProductoNoEncontradoException.class)`. Añade `mensajeError` con el `getMessage()` de la excepción, «No se encontró el producto con ID {id}», y devuelve `"redirect:/productos"`. No requiere un getter de ID, porque el mensaje ya incorpora el ID. Complementa las operaciones IW-03, IW-04 e IW-05. | No aplica |
| `public ResponseEntity<String> manejarErrorPersistencia(RuntimeException excepcion)` | `@ExceptionHandler({DataAccessException.class, TransactionException.class})`. Atiende los fallos de persistencia que salen de la consulta del listado o de la carga de edición. Devuelve HTTP 503 con el HTML de `construirRespuestaError()`, sin redirigir y sin exponer el texto de la excepción. | No aplica |
| `private ResponseEntity<String> construirRespuestaError()` | Prepara la respuesta 503 con `text/html; charset=UTF-8` y un cuerpo fijo con el mensaje general y el enlace **Volver al listado**. No consulta la base ni requiere una tercera plantilla. | No aplica |

El manejador solo reconoce `ProductoNoEncontradoException`, `DataAccessException` y `TransactionException`; no captura cualquier `RuntimeException` ni sustituye el manejo local de `IllegalArgumentException`.

#### ProductoService

| Dato | Definición |
| --- | --- |
| Tipo | Clase. |
| Paquete | `com.equipo.gestorproductos.service` |
| Componente | Gestión de productos. |

Concentra la lógica de negocio del catálogo: valida y normaliza nombre, precio, IDs y selección; comprueba la existencia de productos y coordina las operaciones con `ProductoRepository`. Se anota con `@Service` y `@Transactional` a nivel de clase. Las lecturas `listar` y `obtenerPorId` usan `@Transactional(readOnly = true)`. No conoce rutas, vistas ni mensajes flash.

**Dependencias y relaciones**

| Clase o interfaz relacionada | Relación y propósito |
| --- | --- |
| `ProductoRepository` | Asociación dirigida mediante `productoRepository`, inyectado por constructor. Utiliza las operaciones IP-01 a IP-06. |
| `Producto` | Entidad que consulta, crea, modifica y devuelve. |
| `ProductoNoEncontradoException` | Excepción que lanza cuando un producto solicitado no existe. |
| `Sort` | Define el orden ascendente por ID de `listar`. |
| `ProductoController` | Consume las operaciones IG-01 a IG-06 de Gestión de productos. |

**Atributos**

| Nombre | Tipo | Visibilidad | Valor inicial o asignación | Descripción |
| --- | --- | --- | --- | --- |
| `productoRepository` | `ProductoRepository` | `private final` | Inyectado mediante el constructor. | Acceso a los datos del catálogo. |
| `NOMBRE_MAX_LONGITUD` | `int` | `private static final` | `100` | Longitud máxima del nombre tras recortarlo. |
| `PRECIO_MAXIMO` | `BigDecimal` | `private static final` | `new BigDecimal("99999999.99")` | Precio máximo permitido; el mínimo es cero. |
| `PRECIO_ESCALA_MAXIMA` | `int` | `private static final` | `2` | Máximo de decimales del precio. |
| `MSG_ID_INVALIDO` | `String` | `private static final` | `"El ID del producto debe ser un número positivo"` | Mensaje para un ID nulo o no positivo. |
| `MSG_NOMBRE_OBLIGATORIO` | `String` | `private static final` | `"El nombre es obligatorio"` | Mensaje para un nombre nulo, vacío o de solo espacios. |
| `MSG_NOMBRE_LARGO` | `String` | `private static final` | `"El nombre no puede exceder 100 caracteres"` | Mensaje para un nombre demasiado largo. |
| `MSG_PRECIO_OBLIGATORIO` | `String` | `private static final` | `"El precio es obligatorio"` | Mensaje para un precio nulo. |
| `MSG_PRECIO_RANGO` | `String` | `private static final` | `"El precio debe estar entre 0 y 99999999.99"` | Mensaje para un precio fuera del rango. |
| `MSG_PRECIO_DECIMALES` | `String` | `private static final` | `"El precio admite como máximo dos decimales"` | Mensaje para un precio con escala mayor que dos. |
| `MSG_SELECCION_VACIA` | `String` | `private static final` | `"Selecciona al menos un producto"` | Mensaje para una selección nula o vacía. |
| `MSG_SELECCION_INVALIDA` | `String` | `private static final` | `"La selección contiene IDs no válidos"` | Mensaje para IDs nulos o no positivos. |

**Operaciones**

| Firma completa | Descripción | Componente e interfaz |
| --- | --- | --- |
| `public ProductoService(ProductoRepository productoRepository)` | Inicializa el servicio con el repositorio que Spring administra. | No aplica |
| `public List<Producto> listar()` | Consulta mediante `findAll(Sort)` (IP-01). Devuelve todos los productos por ID ascendente o una lista vacía. | Gestión de productos · IG-01 |
| `public Producto obtenerPorId(Long id)` | Valida el ID y consulta mediante `findById` (IP-02). Lanza `IllegalArgumentException` si el ID es inválido y `ProductoNoEncontradoException` si no existe. | Gestión de productos · IG-02 |
| `public Producto crear(String nombre, BigDecimal precio)` | Valida y recorta el nombre, valida el precio y guarda un producto nuevo con `save` (IP-04). Devuelve la entidad con el ID generado. | Gestión de productos · IG-03 |
| `public Producto actualizar(Long id, String nombre, BigDecimal precio)` | Valida el ID, busca el producto, valida los datos y guarda la entidad existente con `save` (IP-04), conservando el ID. Lanza `IllegalArgumentException` si los datos son inválidos y `ProductoNoEncontradoException` si falta el producto. | Gestión de productos · IG-04 |
| `public void eliminar(Long id)` | Valida el ID, busca el producto con `findById` (IP-02) y lo elimina con `delete` (IP-05). Lanza `IllegalArgumentException` si el ID es inválido y `ProductoNoEncontradoException` si no existe. | Gestión de productos · IG-05 |
| `public void eliminarSeleccionados(List<Long> ids)` | Valida la selección, carga los productos de los IDs únicos con `findAllById` (IP-03) y elimina los productos seleccionados con `deleteAll` (IP-06) dentro de una sola transacción. Si falta un ID, no elimina ninguno; si ocurre un fallo durante el borrado, la transacción se revierte. | Gestión de productos · IG-06 |
| `private void validarId(Long id)` | Rechaza un ID nulo o no positivo mediante `IllegalArgumentException`. | No aplica |
| `private Producto buscarExistente(Long id)` | Devuelve el producto de `findById` o lanza `ProductoNoEncontradoException(id)`. | No aplica |
| `private String validarNombre(String nombre)` | Recorta con `strip()`, exige un nombre no vacío y limita su longitud a 100 puntos de código. | No aplica |
| `private BigDecimal validarPrecio(BigDecimal precio)` | Exige precio dentro del rango y con escala máxima de dos; lo normaliza a escala 2 sin redondeo mediante `RoundingMode.UNNECESSARY`. | No aplica |
| `private Set<Long> validarSeleccion(List<Long> ids)` | Rechaza selecciones vacías e IDs nulos o no positivos; devuelve un `LinkedHashSet` sin repetidos y en orden recibido. | No aplica |

El servicio exige IDs positivos, nombres de 1 a 100 caracteres después del recorte y precios de 0 a 99999999.99 con hasta dos decimales. Rechaza los argumentos inválidos con `IllegalArgumentException`. Al actualizar, comprueba que el producto exista antes de validar los cambios. Para eliminar una selección, valida los IDs, descarta los repetidos y busca los productos con `findAllById`. Si falta alguno, lanza `ProductoNoEncontradoException` con el primer ID ausente antes de borrar. Si están todos, llama a `deleteAll` en la misma transacción. Un fallo de persistencia revierte la operación completa y se comunica a la capa de presentación.

#### ProductoRepository

| Dato | Definición |
| --- | --- |
| Tipo | Interfaz. |
| Paquete | `com.equipo.gestorproductos.repository` |
| Componente | Persistencia de productos. |

Da acceso a la tabla `productos` mediante Spring Data JPA; Spring genera su implementación en tiempo de ejecución. Extiende `JpaRepository<Producto, Long>` y no declara métodos propios. Solo accede a los datos: la validación y la interpretación de los resultados ausentes corresponden a `ProductoService`.

**Dependencias y relaciones**

| Clase o interfaz relacionada | Relación y propósito |
| --- | --- |
| `JpaRepository<Producto, Long>` | Generalización: de ella hereda las operaciones de consulta, guardado y eliminación. |
| `Producto` | Dependencia por argumento de tipo: es la entidad que gestiona. |
| `Long` | Dependencia por argumento de tipo: es el tipo de la clave primaria. |
| `ProductoService` | Es usada por el servicio, que consume sus operaciones heredadas (IP-01 a IP-06). |

**Atributos**

No aplica. La interfaz no declara atributos.

**Operaciones**

El servicio utiliza las siguientes operaciones públicas heredadas de `JpaRepository<Producto, Long>`.

| Firma completa | Descripción | Componente e interfaz de salida |
| --- | --- | --- |
| `List<Producto> findAll(Sort sort)` | Recupera todos los productos con el orden indicado; lista vacía si no hay registros. | Persistencia de productos · IP-01 |
| `Optional<Producto> findById(Long id)` | Busca un producto por su clave primaria. Devuelve un `Optional` vacío cuando no existe; el servicio lo interpreta. | Persistencia de productos · IP-02 |
| `List<Producto> findAllById(Iterable<Long> ids)` | Recupera los productos existentes entre los IDs recibidos. Puede devolver menos registros que IDs solicitados; el servicio compara el resultado. | Persistencia de productos · IP-03 |
| `<S extends Producto> S save(S entity)` | Inserta el producto si su ID es nulo (MySQL genera el ID) o actualiza el existente. Devuelve el producto guardado. | Persistencia de productos · IP-04 |
| `void delete(Producto entity)` | Elimina el registro del producto recibido. | Persistencia de productos · IP-05 |
| `void deleteAll(Iterable<? extends Producto> entities)` | Elimina los registros de los productos recibidos dentro de la transacción en curso. | Persistencia de productos · IP-06 |

#### Producto

| Dato | Definición |
| --- | --- |
| Tipo | Clase (entidad JPA). |
| Paquete | `com.equipo.gestorproductos.model` |
| Componente | Modelo compartido por Presentación web, Gestión de productos y Persistencia de productos. |

Representa un producto y su correspondencia con una fila de `productos`. Se anota con `@Entity` y `@Table(name = "productos")`. No valida ni normaliza datos; esa responsabilidad pertenece a `ProductoService`. El mapeo de sus atributos se describe en el apartado 7.3.

**Dependencias y relaciones**

| Clase o interfaz relacionada | Relación y propósito |
| --- | --- |
| Tabla `productos` (MySQL) | Correspondencia objeto-relacional mediante JPA: cada instancia equivale a una fila. |
| `ProductoRepository` | Es la entidad gestionada por el repositorio. |
| `ProductoService` | Es creada, modificada y devuelta por el servicio. |
| `ProductoController` | Es el producto que el controlador muestra y captura; solo `nombre` y `precio` son enlazables. |

**Atributos**

| Nombre | Tipo | Visibilidad | Valor inicial o asignación | Descripción |
| --- | --- | --- | --- | --- |
| `id` | `Long` | `private` | `null` hasta que MySQL lo genera al guardar. | Clave primaria autoincremental; no editable. |
| `nombre` | `String` | `private` | `null`; el servicio asigna el valor validado y recortado. | Nombre obligatorio de hasta 100 caracteres. |
| `precio` | `BigDecimal` | `private` | `null`; el servicio asigna el valor validado con escala 2. | Precio obligatorio en MXN, entre 0 y 99999999.99. |

**Operaciones**

| Firma completa | Descripción | Componente e interfaz |
| --- | --- | --- |
| `public Producto()` | Crea un producto con sus atributos en `null`; constructor requerido por JPA. | No aplica |
| `public Long getId()` | Devuelve el identificador, o `null` antes de guardar. | No aplica |
| `public void setId(Long id)` | Asigna el identificador; el formulario no lo enlaza y el servicio no lo toma de la captura. | No aplica |
| `public String getNombre()` | Devuelve el nombre del producto. | No aplica |
| `public void setNombre(String nombre)` | Asigna el nombre sin validarlo ni recortarlo. | No aplica |
| `public BigDecimal getPrecio()` | Devuelve el precio del producto. | No aplica |
| `public void setPrecio(BigDecimal precio)` | Asigna el precio sin validarlo ni redondearlo. | No aplica |

#### ProductoNoEncontradoException

| Dato | Definición |
| --- | --- |
| Tipo | Excepción (no verificada). |
| Paquete | `com.equipo.gestorproductos.exception` |
| Componente | Gestión de productos. |

Indica que el producto solicitado ya no existe. `ProductoService` lanza la excepción y `ProductoExceptionHandler` redirige al listado con el mensaje que identifica el registro faltante.

**Dependencias y relaciones**

| Clase o interfaz relacionada | Relación y propósito |
| --- | --- |
| `RuntimeException` | Generalización: excepción no verificada, que no obliga a declarar `throws`. |
| `ProductoService` | Es lanzada por el servicio en `obtenerPorId`, `actualizar`, `eliminar` y `eliminarSeleccionados`. |
| `ProductoController` | Dependencia por propagación: la deja salir hacia el manejador. |
| `ProductoExceptionHandler` | Es atendida por el manejador, que toma de ella el mensaje. |

**Atributos**

| Nombre | Tipo | Visibilidad | Valor inicial o asignación | Descripción |
| --- | --- | --- | --- | --- |
| `serialVersionUID` | `long` | `private static final` | `1L` | Versión de serialización de la excepción. |

**Operaciones**

| Firma completa | Descripción | Componente e interfaz de salida |
| --- | --- | --- |
| `public ProductoNoEncontradoException(Long id)` | Crea la excepción con el mensaje «No se encontró el producto con ID {id}». No guarda el ID en un atributo: el mensaje ya lo incorpora. | No aplica |
| `public String getMessage()` | Devuelve el mensaje de la excepción. Heredada de `Throwable`; no se sobrescribe. | No aplica |

### 6.2. Diagrama general de clases

El controlador depende del servicio. El servicio utiliza el repositorio, gestiona entidades `Producto` y lanza `ProductoNoEncontradoException`. El manejador se aplica a las operaciones del controlador. El repositorio hereda las operaciones de `JpaRepository` y la excepción de negocio extiende `RuntimeException`.

![Diagrama general de clases del Gestor de Productos](diagramas/clases-presentacion.png)

**Figura 6.2.** Clases e interfaz del catálogo, con sus atributos, operaciones y relaciones.

## 7. Diseño de datos

### 7.1. Base de datos y tabla productos

La base de datos `gestor_productos` almacena el catálogo en la tabla `productos`. Cada fila representa un producto independiente, identificado mediante una clave única y compuesto por su nombre y precio.

Los scripts `sql/00-crear-base.sql` y `sql/01-crear-tabla-productos.sql` crean la base y la tabla. La configuración `spring.jpa.hibernate.ddl-auto=none` mantiene la administración del esquema mediante estos scripts.

### 7.2. Diccionario de datos y restricciones

| Campo | Descripción | Tipo en MySQL | Restricciones |
| --- | --- | --- | --- |
| `id` | Identificador único del producto. | `BIGINT` | Clave primaria, obligatoria y autoincremental. Se genera al registrar el producto y se conserva al editarlo. |
| `nombre` | Nombre del producto mostrado en el catálogo. | `VARCHAR(100)` | Obligatorio, de 1 a 100 caracteres después de recortar espacios al principio y al final. Se permiten nombres repetidos. |
| `precio` | Importe del producto en pesos mexicanos. | `DECIMAL(10,2)` | Obligatorio, entre 0 y 99999999.99, con hasta dos decimales. |

La restricción `ck_productos_precio` exige un precio mayor o igual que cero en MySQL. La tabla utiliza `PRIMARY KEY` y `AUTO_INCREMENT` para `id`, y `NOT NULL` para los campos obligatorios. El servidor valida el nombre y el precio antes de guardar, de acuerdo con las reglas del producto. Los precios inválidos se rechazan sin redondearlos para ajustarlos al límite de decimales. Los importes se muestran con dos decimales.

El usuario captura únicamente el nombre y el precio. El identificador permite distinguir los registros incluso cuando compartan el mismo nombre.

### 7.3. Correspondencia entre la tabla y la entidad Producto

La entidad `Producto` representa una fila de `productos`. Sus atributos mantienen los mismos nombres que las columnas de la tabla.

| Columna | Atributo de Producto | Tipo en Java | Correspondencia |
| --- | --- | --- | --- |
| `id` | `id` | `Long` | Identificador generado por MySQL. Permanece sin asignar hasta el registro de un producto nuevo. |
| `nombre` | `nombre` | `String` | Texto obligatorio con longitud máxima de 100 caracteres. |
| `precio` | `precio` | `BigDecimal` | Valor decimal con precisión de 10 dígitos y escala de 2, correspondiente a `DECIMAL(10,2)`. |

El mapeo JPA asocia la entidad con la tabla y establece la generación del identificador, la obligatoriedad de los campos, la longitud del nombre y la precisión y escala del precio. `BigDecimal` permite representar los importes mediante valores decimales.

`ProductoRepository` utiliza esta correspondencia para consultar y guardar los registros. `ProductoService` aplica las reglas y coordina las transacciones, incluida la eliminación múltiple, que se deshace por completo si ocurre un fallo o alguno de los productos solicitados ya no existe.

## 8. Descripción de secuencias

### 8.1. Secuencia de cada caso de uso principal

Los recorridos relacionan las rutas del navegador con los contratos del apartado 4. Cada caso de uso conserva su nombre, descripción y diagrama UML; las figuras se acompañan de sus archivos PNG y fuentes editables de Astah en `diagramas/`.

#### 8.1.1. Consultar productos

**Nombre:** Consultar productos (CU-01, RF-01).

**Descripción:** Al entrar por `/`, el navegador recibe una redirección a `/productos`. En `GET /productos` (IW-01), el controlador llama a `listar()` (IG-01). El servicio utiliza `findAll(Sort)` (IP-01) para consultar los registros por ID ascendente. El controlador entrega la lista a `productos/listado`. Si está vacía, la página muestra «No hay productos registrados» y permite crear un producto. Si falla la consulta, el manejador devuelve HTTP 503 con un mensaje general y un enlace para volver al listado.

**Diagrama UML**

![Secuencia de consultar productos](diagramas/Secuencia_ConsultarProductos.png)

**Figura 8.1.1.** Consultar productos.

#### 8.1.2. Crear producto

**Nombre:** Crear producto (CU-02, RF-02).

**Descripción:** `GET /productos/nuevo` (IW-02) abre el formulario vacío en modo `crear`. Al pulsar Guardar, el navegador envía `POST /productos`. Si fallan la conversión o la validación, el controlador devuelve los valores y sus errores sin llamar al servicio. Con datos válidos, `crear(nombre, precio)` (IG-03) recorta el nombre, comprueba el precio y guarda la entidad con `save` (IP-04). MySQL asigna el ID y el usuario vuelve a `/productos` con «Producto creado correctamente». Si el servicio rechaza los datos o falla la transacción, el formulario conserva la captura y muestra el error. Cancelar vuelve al listado sin guardar.

**Diagrama UML**

![Secuencia de crear producto](diagramas/Secuencia_CrearProducto.png)

**Figura 8.1.2.** Crear producto.

#### 8.1.3. Editar producto

**Nombre:** Editar producto (CU-03, RF-03).

**Descripción:** En `GET /productos/{id}/editar` (IW-03), `obtenerPorId(id)` (IG-02) valida el ID y consulta `findById` (IP-02). El controlador carga el formulario en modo `editar`. Al guardar mediante `POST /productos/{id}`, usa el ID de la ruta. Si los campos son válidos, `actualizar` (IG-04) comprueba la existencia del producto y guarda los cambios con `save` (IP-04). La redirección conserva el ID y muestra «Producto actualizado correctamente». Cancelar regresa al listado. Si el registro desaparece al abrir o guardar, el manejador redirige con el ID faltante. Un fallo de lectura al abrir produce HTTP 503. Un error de validación o persistencia durante el guardado devuelve el formulario con la captura.

**Diagrama UML**

![Secuencia de editar producto](diagramas/Secuencia_EditarProducto.png)

**Figura 8.1.3.** Editar producto.

#### 8.1.4. Eliminar producto

**Nombre:** Eliminar producto (CU-04, RF-04).

**Descripción:** «Eliminar» abre un diálogo que identifica el producto. Cancelar cierra el diálogo. Confirmar envía `POST /productos/{id}/eliminar` (IW-04). El servicio recibe `eliminar(id)` (IG-05), valida el ID, busca con `findById` (IP-02) y borra con `delete` (IP-05). El controlador redirige a `/productos` con «Producto eliminado correctamente». Si el registro ya no existe, el manejador comunica el ID faltante. Si el ID es numérico pero no positivo, o falla la transacción, el controlador redirige con un mensaje de error.

**Diagrama UML**

![Secuencia de eliminar producto](diagramas/Secuencia_EliminarProducto.png)

**Figura 8.1.4.** Eliminar producto.

#### 8.1.5. Eliminar seleccionados

**Nombre:** Eliminar seleccionados (CU-05, CU-06 y CU-07, RF-05 a RF-07).

**Descripción:** Las casillas de cada fila actualizan el contador en el navegador. La casilla del encabezado selecciona o desmarca todas. Si la selección es parcial queda indeterminada. Sin productos marcados, «Eliminar seleccionados» muestra «Selecciona al menos un producto». Con selección parcial, el diálogo enumera nombres e IDs. Con selección total, indica el número de productos del listado. Cancelar conserva las casillas sin enviar una solicitud.

Al confirmar, el navegador envía los `ids` por `POST /productos/eliminar-seleccionados` (IW-05). `eliminarSeleccionados(ids)` (IG-06) valida la selección, elimina IDs repetidos de la solicitud y recupera las entidades con `findAllById` (IP-03). Si están todas, las elimina con `deleteAll` (IP-06) en una sola transacción. El listado muestra «Productos seleccionados eliminados correctamente». Eliminar todos usa esta misma ruta con todas las filas marcadas. Un ID faltante detiene la operación antes de borrar. Un fallo durante el borrado revierte la transacción. Si falta el parámetro `ids`, el controlador pasa una lista vacía y redirige con el aviso de selección.

**Diagrama UML**

![Secuencia de eliminar seleccionados](diagramas/Secuencia_EliminarSeleccionados.png)

**Figura 8.1.5.** Eliminar seleccionados.

## 9. Despliegue y ejecución

### 9.1. Entorno y requisitos de ejecución

La aplicación se ejecuta en el equipo local. Spring Boot inicia el servidor Tomcat integrado y se conecta al servicio MySQL.

| Elemento | Versión o uso |
| --- | --- |
| Java | JDK 17. La guía del equipo registra Eclipse Temurin 17.0.19. |
| MySQL Server | 8.4.13, de la rama 8.4 LTS. |
| Maven Wrapper | Usa Maven 3.9.16. El primer arranque requiere internet para descargar Maven y las dependencias. |
| Spring Boot | 4.2.0, fijada en el archivo `pom.xml`. |
| Navegador | Permite acceder al catálogo por HTTP. JavaScript controla la selección de filas y los diálogos de confirmación. |

IntelliJ IDEA es opcional para el arranque. MySQL Workbench proporciona una interfaz gráfica para ejecutar los scripts y WampServer permite administrar MySQL en Windows. También se puede utilizar un cliente de línea de comandos.

### 9.2. Preparación de la base de datos y configuración local

1. Inicia MySQL y abre una conexión con una cuenta autorizada para crear la base y la tabla. Si utilizas WampServer, elige el servicio de MySQL. La consulta `SELECT VERSION(), @@port;` muestra la versión y el puerto de la conexión.
2. Ejecuta completo [00-crear-base.sql](../sql/00-crear-base.sql) para crear `gestor_productos`.
3. Ejecuta completo [01-crear-tabla-productos.sql](../sql/01-crear-tabla-productos.sql) para seleccionar la base y crear `productos`. En Workbench abre cada script mediante **File → Open SQL Script** y ejecútalo con el botón del rayo, sin seleccionar texto. Hibernate utiliza `ddl-auto=none` y deja la creación del esquema a los scripts.
4. Desde la raíz del proyecto, donde se encuentra `pom.xml`, crea `application-local.properties` a partir de la [plantilla](../application-local.properties.example) con el comando correspondiente.

| Sistema | Crear el archivo personal |
| --- | --- |
| macOS | `cp application-local.properties.example application-local.properties` |
| Windows PowerShell | `Copy-Item application-local.properties.example application-local.properties` |

En la copia local, configura `spring.datasource.url` con `jdbc:mysql://localhost:3306/gestor_productos`. Ajusta el host y el puerto a tu instalación. En `spring.datasource.username` y `spring.datasource.password`, escribe las credenciales de una cuenta con permisos para consultar, insertar, actualizar y eliminar registros de la tabla. Git ignora el archivo personal. Las credenciales permanecen en tu equipo y la plantilla compartida conserva sus valores de ejemplo.

Opcionalmente, en MySQL Workbench puedes comprobar los registros antes de iniciar la aplicación:

```sql
SELECT id, nombre, precio
FROM gestor_productos.productos
ORDER BY id;
```

### 9.3. Inicio y comprobación de la aplicación

Con MySQL activo, abre la terminal en la raíz del repositorio, donde se encuentran `pom.xml`, `mvnw` y `mvnw.cmd`. La consulta de versión muestra el Maven y el JDK que utiliza el Wrapper.

| Sistema | Consultar la versión | Iniciar la aplicación |
| --- | --- | --- |
| macOS | `./mvnw -version` | `./mvnw spring-boot:run` |
| Windows PowerShell | `.\mvnw.cmd -version` | `.\mvnw.cmd spring-boot:run` |

En IntelliJ IDEA, abre la raíz como proyecto Maven, selecciona JDK 17 y ejecuta `GestorProductosApplication.main` con la raíz como directorio de trabajo.

Cuando la consola muestre `Started GestorProductosApplication`, abre [el catálogo local](http://localhost:8080/productos). Con la tabla vacía aparecen «No hay productos registrados» y «Nuevo producto». Si hay registros, comprueba que aparecen por ID ascendente y que los precios muestran dos decimales. Si ejecutaste la consulta opcional del [apartado 9.2](#92-preparación-de-la-base-de-datos-y-configuración-local), compara los ID, nombres y precios con las filas del listado. La dirección `/` también redirige al catálogo. Para detener la aplicación pulsa **Ctrl+C** en la terminal o **Stop** en IntelliJ.

## 10. Demostración del sistema

### 10.1. Escenarios de demostración

| Escenario | Acción | Resultado |
| --- | --- | --- |
| Listado (RF-01) | Abrir el catálogo. | Filas por ID ascendente o aviso de catálogo vacío. |
| Creación (RF-02) | Registrar un producto con nombre y precio válidos. | Aparece la nueva fila con su ID y el mensaje de éxito. |
| Edición (RF-03) | Cambiar el nombre o el precio de una fila. | Los cambios se muestran con el mismo ID. |
| Eliminación individual (RF-04) | Eliminar un producto y confirmar. | Solo desaparece esa fila. |
| Selección parcial (RF-05) | Marcar varias filas y confirmar la eliminación. | Desaparecen las filas marcadas. |
| Selección total (RF-06, RF-07) | Marcar el encabezado y confirmar «Eliminar seleccionados». | Se eliminan todos los productos seleccionados. Con el catálogo vacío aparece el aviso correspondiente. |
| Cancelación (RF-02 a RF-05) | Cancelar un formulario o una confirmación. | Se conservan los datos almacenados. |
| Sin selección (RF-05) | Pulsar «Eliminar seleccionados» sin marcar filas. | Se muestra «Selecciona al menos un producto». |
| Validación fallida (RF-02, RF-03) | Enviar un precio con tres decimales. | Se conserva la captura y se indica el error en el campo de precio. |
### 10.2. Enlace al video de ejecución

[![Previsualización de la demostración del Gestor de Productos](./video-demostracion.png)](https://youtu.be/I0WQHN3izkQ)

[Ver el video de ejecución en YouTube: Gestor de Productos CRUD](https://youtu.be/I0WQHN3izkQ)

## Anexo A. Glosario y abreviaturas

| Término | Significado en el proyecto |
| --- | --- |
| CRUD | Crear, consultar, actualizar y eliminar (*Create, Read, Update, Delete*). |
| HTTP | Protocolo de transferencia de hipertexto. El navegador usa GET para abrir páginas y POST para enviar cambios. |
| ID | Identificador único que distingue cada producto. |
| IG | Interfaces de Gestión de productos, IG-01 a IG-06. |
| IP | Interfaces de Persistencia de productos, IP-01 a IP-06. |
| IW | Interfaces de Presentación web, IW-01 a IW-05. |
| JDBC | *Java Database Connectivity*. API que utiliza el controlador MySQL Connector/J para conectar Java con MySQL. |
| JDK | *Java Development Kit*. Herramientas para compilar y ejecutar el proyecto Java. |
| JPA | API de persistencia de Java, actualmente Jakarta Persistence. Mapea entidades a tablas. |
| MVC | Modelo–Vista–Controlador. Organiza la interacción entre los datos, la vista y el controlador web. |
| MXN | Código del peso mexicano, moneda del catálogo. |
| UML | Lenguaje Unificado de Modelado, utilizado para los diagramas de casos de uso, componentes, clases y secuencias. |
