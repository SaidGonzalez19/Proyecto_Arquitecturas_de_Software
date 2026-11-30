# Diseño prescriptivo: Gestor de Productos

**Asignatura:** Arquitecturas de Software  
**Versión:** inicial
**Repositorio:** [SaidGonzalez19/Proyecto_Arquitecturas_de_Software](https://github.com/SaidGonzalez19/Proyecto_Arquitecturas_de_Software)

**Equipo:** Couoh Concha Valeria Fernanda, Gonzalez Alcocer Fabio Leonardo, Gonzalez Chablé Said Alfredo y Pacheco Pacheco Ramón Alonso.

Este documento reúne el diseño prescriptivo del Gestor de Productos, una aplicación web con Java, Spring y MySQL para consultar, crear, editar y eliminar productos. Es la versión inicial: documenta el diseño acordado y se actualizará durante el desarrollo. El enlace al video de ejecución queda pendiente (apartado 9.2) hasta que la aplicación funcione y se comprueben los recorridos.

| Apartados | Responsable |
| --- | --- |
| 1, 8 y 9; integración y PDF | Valeria |
| 2 y fichas de `ProductoController` y `ProductoExceptionHandler` (6) | Fabio |
| 3, 4, 5 y 7; diagrama general de clases (6.2) | Said |
| Fichas de `ProductoService`, `ProductoRepository`, `Producto` y `ProductoNoEncontradoException` (6) | Ramón |

Los aportes originales se conservan en `docs/diseno/aportes/` y los diagramas, con sus archivos editables de Astah, en `docs/diagramas/`.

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
    - [5.1. Árbol de paquetes y archivos previstos](#51-árbol-de-paquetes-y-archivos-previstos)
    - [5.2. Correspondencia entre archivos y componentes](#52-correspondencia-entre-archivos-y-componentes)
- [6. Descripción de clases e interfaces Java](#6-descripción-de-clases-e-interfaces-java)
    - [6.1. Descripción individual según el formato solicitado](#61-descripción-individual-según-el-formato-solicitado)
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
- [9. Descripción de caso de uso](#9-descripción-de-caso-de-uso)
    - [9.1. Escenarios de demostración](#91-escenarios-de-demostración)
    - [9.2. Enlace al video de ejecución](#92-enlace-al-video-de-ejecución)

## 1. Descripción de funcionalidades

### 1.1. Objetivo
Desarrollar una aplicación web con Java y Spring que permita consultar, registrar,
modificar y eliminar productos almacenados en MySQL, mediante una interfaz sencilla.
La aplicación se ejecuta de forma local y se utiliza desde un navegador.

### 1.2. Alcance
El alcance inicial comprende las operaciones del catálogo. La búsqueda por nombre y la paginación quedan como tentativas,
una vez completadas las funcionalidades principales. El sistema tiene un único módulo: la gestión del catálogo de productos.
Cada producto es un registro independiente con identificador, nombre y precio. Existe un solo actor: el **usuario de la aplicación**.
Quedan fuera de esta versión la gestión de usuarios, las ventas y las existencias.

### 1.3. Requisitos funcionales
| Identificador | Funcionalidad          | Comportamiento esperado                                                                                                                      |
|---------------|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| RF-01         | Consultar productos    | Al entrar a la aplicación se muestra una tabla con el identificador, nombre y precio de los productos registrados.                           |
| RF-02         | Crear producto         | El botón superior «Nuevo producto» abre un formulario para capturar nombre y precio. El identificador se genera automáticamente.             |
| RF-03         | Editar producto        | Cada fila tiene una opción para abrir el formulario con los datos actuales y guardar sus cambios, conservando el identificador.              |
| RF-04         | Eliminar producto      | Cada fila tiene una opción para borrar ese producto, previa confirmación.                                                                    |
| RF-05         | Eliminar seleccionados | Cada fila tiene una casilla. El botón superior «Eliminar seleccionados» permite borrar los productos marcados, previa confirmación.          |
| RF-06         | Seleccionar todos      | La casilla del encabezado permite marcar o desmarcar todos los productos del listado.                                                        |
| RF-07         | Eliminar todos         | Al marcar todos los productos con la casilla del encabezado, el botón «Eliminar seleccionados» permite borrarlos todos, previa confirmación. |

Después de guardar o eliminar, la aplicación vuelve al listado y muestra un mensaje con el resultado. Los formularios permiten
cancelar y regresar sin guardar; cancelar una eliminación conserva los registros.

### 1.4. Reglas del producto
| Campo    | Regla                                                                                                                               |
|----------|-------------------------------------------------------------------------------------------------------------------------------------|
| `id`     | Se genera automáticamente. El usuario no lo captura ni lo modifica.                                                                 |
| `nombre` | Obligatorio, de 1 a 100 caracteres después de recortar los espacios exteriores. Se permiten nombres repetidos.                      |
| `precio` | Obligatorio, entre 0 y 99999999.99, con hasta dos decimales. Se interpreta en pesos mexicanos (MXN) y se muestra con dos decimales. |

Reglas generales de comportamiento:

- Los datos se validan en el servidor.
- Los precios inválidos se rechazan; no se redondean para ajustarlos al límite de decimales.
- Si un formulario contiene datos inválidos, se muestran los errores y se conserva lo capturado.
- Si no hay productos, se muestra «No hay productos registrados» y sigue disponible la creación.
- Si se intenta eliminar sin seleccionar registros, se solicita seleccionar al menos uno («Selecciona al menos un producto»).
- La eliminación múltiple se realiza en una sola transacción. Si falla o alguno de los productos ya no existe, se deshacen los cambios para evitar un borrado parcial.
- Al abrir para edición, modificar o eliminar un producto inexistente, la aplicación comunica el problema y permite regresar al listado.
- Una selección con identificadores repetidos se procesa una sola vez.

### 1.5. Diagrama de casos de uso
![Diagrama de casos de uso del Gestor de Productos](diagramas/CasosdeUso_GestordeProductos.png)

**Figura 1.5.** Casos de uso del Gestor de Productos. El único actor es el usuario de la aplicación; CU-07 incluye CU-05 y CU-06. [Fuente editable](diagramas/Diagrama-Casos-De-Uso.asta)

### 1.6. Descripción de los casos de uso y resultados esperados

#### CU-01. Consultar productos (RF-01)
- **Actor:** Usuario.
- **Precondiciones:** la aplicación está en ejecución.
- **Flujo principal:**
    1. El usuario entra a la aplicación.
    2. El sistema obtiene los productos ordenados por identificador ascendente.
    3. El sistema muestra la tabla con identificador, nombre y precio (MXN, dos decimales), una casilla y las opciones
       editar y eliminar en cada fila, y los botones superiores «Nuevo producto» y «Eliminar seleccionados».
- **Alternativas:**
    - *A1. Listado vacío:* si no existen productos registrados, el sistema muestra el mensaje «No hay productos registrados»
      y mantiene disponible la opción «Nuevo producto».
    - *A2. Error al consultar los productos:* si ocurre un problema al obtener los datos, el sistema muestra un mensaje
      indicando que no fue posible cargar el listado, sin exponer detalles técnicos internos.
- **Resultado esperado:** el usuario ve el catálogo actual, o el aviso de listado vacío.

#### CU-02. Crear producto (RF-02)
- **Actor:** Usuario.
- **Precondiciones:** el usuario se encuentra en el listado de productos.
- **Flujo principal:**
    1. El usuario selecciona la opción «Nuevo producto».
    2. El sistema muestra el formulario vacío en modo creación.
    3. El usuario captura nombre y precio del producto y envía el formulario.
    4. El sistema valida los datos ingresados y elimina los espacios en blanco al inicio y al final del nombre.
    5. El sistema guarda el producto con un identificador generado automáticamente.
    6. El sistema regresa al listado y muestra un mensaje de éxito.
- **Alternativas:**
    - *A1. Datos inválidos:* si el nombre está vacío o supera los 100 caracteres, o si el precio está vacío, no es numérico,
      está fuera del rango permitido o tiene más de dos decimales, el sistema muestra los errores correspondientes y
      conserva los datos capturados. El producto no se guarda y el precio no se redondea.
    - *A2. Cancelación del registro:* si el usuario cancela, el sistema regresa al listado sin guardar.
    - *A3. Error al guardar:* si ocurre un fallo de persistencia, el sistema comunica un mensaje general de error,
      sin mostrar detalles internos.
- **Resultado esperado:** el nuevo producto aparece en el listado con su identificador. Los nombres repetidos están permitidos.

#### CU-03. Editar producto (RF-03)
- **Actor:** Usuario.
- **Precondiciones:** el usuario se encuentra en el listado de productos y el producto que desea modificar existe.
- **Flujo principal:**
    1. El usuario selecciona la opción «Editar» correspondiente al producto que desea modificar.
    2. El sistema muestra el formulario en modo edición con los datos actuales del producto.
    3. El usuario modifica nombre, precio o ambos, y envía el formulario.
    4. El sistema valida los datos ingresados.
    5. El sistema actualiza el producto conservando su identificador.
    6. El sistema regresa al listado y muestra un mensaje de éxito.
- **Alternativas:**
    - *A1. Datos inválidos:* si el nombre está vacío o supera los 100 caracteres, o si el precio está
      vacío, no es numérico, está fuera del rango permitido o tiene más de dos decimales, el sistema muestra los
      errores correspondientes y conserva los datos capturados. No se guardan los cambios y el precio no se redondea.
    - *A2. Cancelación de la edición:* si el usuario cancela, el sistema regresa al listado sin guardar los cambios.
    - *A3. Producto inexistente:* si el producto no existe al abrir el formulario de edición o
      al guardar los cambios, el sistema no realiza la operación, regresa al listado y muestra un mensaje indicando
      que no se encontró el producto.
    - *A4. Error al actualizar:* si ocurre un fallo de persistencia, el sistema comunica un mensaje general de error,
      sin mostrar detalles internos. La información original del producto se conserva.
- **Resultado esperado:** el producto queda actualizado y aparece en el listado con la nueva información,
  su identificador no cambia.

#### CU-04. Eliminar producto (RF-04)
- **Actor:** Usuario.
- **Precondiciones:** el usuario se encuentra en el listado de productos y el producto que desea eliminar existe.
- **Flujo principal:**
    1. El usuario selecciona la opción «Eliminar» correspondiente al producto que desea borrar.
    2. El sistema solicita confirmación.
    3. El usuario confirma la eliminación.
    4. El sistema elimina el producto.
    5. El sistema regresa al listado y muestra un mensaje de éxito.
- **Alternativas:**
    - *A1. Cancelación de la eliminación:* si el usuario cancela en la confirmación, el sistema no realiza la eliminación
      y regresa al listado con el producto conservado.
    - *A2. Producto inexistente:* si el producto no existe al confirmar la eliminación, el sistema no realiza la operación,
      regresa al listado y muestra un mensaje indicando que no se encontró el producto.
    - *A3. Error al eliminar:* si ocurre un fallo de persistencia, el sistema regresa al listado y muestra un mensaje
      general de error, sin mostrar detalles internos. El registro permanece sin cambios y el listado conserva
      la información disponible.
- **Resultado esperado:** el producto deja de aparecer en el listado. Los demás productos permanecen sin modificaciones.

#### CU-05. Eliminar seleccionados (RF-05)
- **Actor:** Usuario.
- **Precondiciones:** el usuario se encuentra en el listado de productos.
- **Flujo principal:**
    1. El usuario marca las casillas correspondientes a uno o más productos que desea eliminar.
    2. El usuario selecciona la opción «Eliminar seleccionados».
    3. El sistema solicita confirmación.
    4. El usuario confirma la operación.
    5. El sistema elimina todos los productos seleccionados en una sola transacción.
    6. El sistema regresa al listado y muestra un mensaje de éxito.
- **Alternativas:**
    - *A1. Sin selección:* si no hay productos marcados, el sistema muestra «Selecciona al menos un producto» y no elimina nada.
    - *A2. Cancelación:* si el usuario cancela en la confirmación, no se envía la operación y no se elimina ningún producto.
    - *A3. Producto inexistente:* si alguno de los productos seleccionados no existe, el sistema revierte todos los cambios,
      regresa al listado y muestra un mensaje indicando que no se encontró el producto.
    - *A4. Error durante la eliminación:* si ocurre un fallo de persistencia, el sistema revierte todos los cambios,
      regresa al listado y muestra un mensaje general de error, sin mostrar detalles internos. Ningún registro debe
      quedar eliminado parcialmente.
- **Resultado esperado:** desaparecen del listado los productos seleccionados. Si ocurre algún error, no se elimina ninguno.

#### CU-06. Seleccionar o desmarcar todos (RF-06)
- **Actor:** Usuario.
- **Precondiciones:** el usuario se encuentra en el listado de productos.
- **Flujo principal:**
    1. El usuario marca la casilla de selección ubicada en el encabezado de la tabla.
    2. El sistema marca automáticamente las casillas de todos los productos que aparecen en el listado.
    3. Si el usuario vuelve a pulsar la casilla del encabezado, el sistema las desmarca todas.
- **Alternativas:**
    - *A1. Listado vacío:* si no existen productos registrados, el listado muestra «No hay productos registrados» y no hay
      productos que seleccionar.
    - *A2. Selección parcial:* si el usuario ha seleccionado manualmente uno o varios productos y posteriormente marca la
      casilla del encabezado, el sistema selecciona todos los productos del listado.
- **Resultado esperado:** todas las casillas de los productos quedan seleccionadas o desmarcadas según la acción del usuario.
  Esta operación únicamente modifica el estado de selección y no elimina ni modifica los registros.

#### CU-07. Eliminar todos (RF-07)
- **Actor:** Usuario.
- **Precondiciones:** el usuario se encuentra en el listado de productos.
- **Flujo principal:**
    1. El usuario marca la casilla de selección ubicada en el encabezado de la tabla para seleccionar todos los productos.
    2. El usuario selecciona la opción «Eliminar seleccionados».
    3. El sistema solicita confirmación.
    4. El usuario confirma la operación.
    5. El sistema elimina todos los productos seleccionados de la base de datos mediante una sola transacción.
    6. El sistema regresa al listado, muestra el mensaje «No hay productos registrados» y un mensaje de éxito.
- **Alternativas:**
    - *A1. Listado vacío:* si no existen productos registrados, no hay nada que seleccionar. Si el usuario pulsa «Eliminar
      seleccionados», el sistema muestra «Selecciona al menos un producto» y no elimina nada.
    - *A2. Cancelación de la eliminación:* si el usuario cancela en la confirmación, el sistema no elimina ningún
      producto y regresa al listado.
    - *A3. Error durante la eliminación:* si ocurre un problema al eliminar o alguno de los productos ya no existe,
      el sistema revierte la operación completa, no elimina ninguno y muestra un mensaje indicando que no fue posible completar la eliminación.
- **Resultado esperado:** todos los productos registrados dejan de aparecer en el listado y se eliminan de la base de datos.
  El listado queda vacío y muestra el mensaje «No hay productos registrados». Si ocurre algún error, todos los productos se conservan.

## 2. Diseño de pantallas

La aplicación presentará un catálogo de productos mediante una interfaz web en español. Se utilizarán fondo claro, tipografía legible, bordes discretos y una distribución uniforme. Todas las pantallas comparten una barra superior con el nombre de la aplicación y el enlace Productos. Las acciones de guardado y creación se identificarán en azul; las de eliminación, en rojo y acompañadas de texto. Los mensajes incluirán texto explicativo, de modo que su significado no dependa exclusivamente del color.

El diseño contiene dos plantillas: un listado y un formulario compartido con modos de creación y edición. No se incorporan cuentas, ventas, existencias, búsqueda ni paginación. Los campos del producto son exclusivamente ID, nombre y precio. Los ejemplos de las imágenes no representan registros que deban insertarse en la base.

Las figuras se incluyen en formato PNG. Las maquetas se han preparado en un lienzo de 1280 × 720; sus PNG tienen 1920 × 1080 píxeles, salvo la figura 2.4a, que es una composición de recortes. El tamaño es una referencia visual y no fija una resolución obligatoria para la implementación web.

### 2.1. Listado de productos

**Acceso previsto:** `GET /` redirige a `/productos`; `GET /productos` muestra el listado (IW-01). El controlador solicitará `ProductoService.listar()` y entregará la colección en el atributo `productos` de la vista `productos/listado`.

La tabla mostrará los productos por ID ascendente. Cada fila incluirá una casilla de selección, ID, nombre, precio y las acciones **Editar** y **Eliminar**. Los precios se mostrarán en pesos mexicanos con dos decimales. El listado recibirá una colección vacía cuando no existan registros, nunca `null`.

![Listado de productos con dos filas seleccionadas](diseno/aportes/imagenes/gui/2-1-listado.png)

**Figura 2.1.** Listado con selección parcial: se han marcado los productos con ID 1 y 3 y la casilla superior muestra el estado indeterminado. Las acciones individuales permanecen disponibles.

| Elemento | Comportamiento previsto |
| --- | --- |
| Nuevo producto | Abre `GET /productos/nuevo`. Se mantiene disponible cuando el listado está vacío. |
| Casilla de fila | Marca o desmarca ese producto. Su valor enviado será el ID y su nombre de campo será `ids`. |
| Casilla del encabezado | Marca o desmarca todos los productos del listado. Se mostrará marcada cuando estén todos seleccionados e indeterminada cuando la selección sea parcial. |
| Eliminar seleccionados | Solicita confirmación y, al aceptar, envía los valores repetidos `ids` a `POST /productos/eliminar-seleccionados`. |
| Editar | Abre `GET /productos/{id}/editar` para precargar el formulario. |
| Eliminar | Solicita confirmación y, al aceptar, envía `POST /productos/{id}/eliminar`. |
| Cantidad seleccionada | Se muestra junto a los botones superiores cuando hay filas marcadas, como referencia visual; no añade un campo al producto ni modifica el contrato web. |

**Selección completa.** Al marcar la casilla del encabezado quedan marcadas todas las filas. Eliminar todos utiliza el mismo botón y la misma ruta que eliminar una selección parcial; no existe una operación de borrado total independiente.

**Listado vacío.** Se muestra la tabla sin filas con el mensaje «No hay productos registrados» y permanece disponible **Nuevo producto**. El botón **Eliminar seleccionados** sigue visible: sin productos marcados no envía nada y comunica «Selecciona al menos un producto».

La selección se realiza en el navegador y no envía solicitudes al servicio hasta confirmar la eliminación. El servidor continúa protegiendo cualquier solicitud que llegue sin IDs.

### 2.2. Formulario en modo creación

**Acceso previsto:** `GET /productos/nuevo` (IW-02). El controlador preparará un `Producto` nuevo con ID nulo y `modo="crear"`. La vista será `productos/formulario` y el envío se realizará mediante `POST /productos`.

![Formulario de creación de un producto](diseno/aportes/imagenes/gui/2-2-formulario-creacion.png)

**Figura 2.2.** Formulario vacío en modo creación. El nombre y el precio son los únicos datos de producto que se capturan.

| Elemento | Regla y comportamiento |
| --- | --- |
| Nombre | Campo `nombre`, obligatorio. Se admitirán entre 1 y 100 caracteres después de recortar los espacios exteriores. Se permitirán nombres repetidos. |
| Precio | Campo `precio`, obligatorio; entre 0 y 99999999.99, con un máximo de dos decimales. Se indicará que debe utilizarse punto decimal, por ejemplo `189.50`. |
| ID | Campo de solo lectura que informa que se asignará al guardar; el formulario no permite capturarlo. |
| Guardar producto | Tras validar, el controlador llama a `crear(nombre, precio)`. |
| Cancelar / Volver al listado | Abre `GET /productos` sin enviar una operación de guardado. |

El formulario compartido de creación y edición usa `novalidate`, por lo que el navegador permite enviar los valores capturados sin ejecutar su validación nativa. En el servidor, Spring MVC convierte el precio a `BigDecimal` y `ProductoController` valida el nombre y el precio. Si hay errores, se devuelve el formulario en el mismo modo, con los mensajes junto a los campos y los datos capturados, incluso si el precio contiene texto como `doce`. Se aceptan `10.5` y `10.50`; se rechaza `10.500` porque supera los dos decimales permitidos.

Si el guardado termina correctamente, se redirige a `/productos` y se muestra «Producto creado correctamente» mediante `mensajeExito` flash. Si hay errores de conversión, validación o reglas del servicio, o si falla la persistencia, se muestra el mismo formulario en modo creación conservando los valores capturados.

### 2.3. Formulario en modo edición

**Acceso previsto:** `GET /productos/{id}/editar` (IW-03). El controlador llamará a `obtenerPorId(id)` y enviará a `productos/formulario` el atributo `producto` con sus datos actuales y `modo="editar"`.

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

Antes de enviar una eliminación se mostrará un diálogo con la acción solicitada y los productos afectados. **Cancelar** cierra el diálogo sin enviar el POST y conserva los registros y la selección. La interfaz espera el resultado del servidor antes de presentar éxito o retirar los registros del listado.

| Variante | Texto del diálogo | Botón de confirmación | Ruta |
| --- | --- | --- | --- |
| Individual | «¿Deseas eliminar este producto?» y «Mouse óptico (ID 2)». | Eliminar producto | `POST /productos/{id}/eliminar` |
| Selección parcial | «Se eliminarán 2 productos:» y la lista de nombres con su ID (figura 2.4a, recorte a). | Eliminar seleccionados | `POST /productos/eliminar-seleccionados` |
| Selección total | «Se eliminarán los 4 productos del listado.» | Eliminar seleccionados | `POST /productos/eliminar-seleccionados` |

#### Validación y conservación del formulario

El controlador comprobará la conversión de los campos y las restricciones de nombre y precio antes de invocar el servicio. `BindingResult` se coloca inmediatamente después del parámetro de formulario y se conserva al devolver la vista. La validación revisa el nombre sin espacios exteriores y el precio mediante `BigDecimal`, sin redondear ni usar `double`. Si un campo tiene un error de conversión, no se añade sobre él un error engañoso de campo vacío. Las reglas siguen protegidas también en `ProductoService`.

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

| Situación | Mensaje / respuesta previstos |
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

El formulario enviará exclusivamente `nombre` y `precio` como datos editables. El ID de actualización procede de la ruta. El borrado múltiple enviará varios valores bajo el nombre `ids`; una ausencia del parámetro se convertirá en colección vacía. No se añaden rutas ni campos de producto al contrato acordado.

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

El sistema será una aplicación web organizada en tres capas: presentación, lógica de negocio y acceso a datos. Se ejecutará como una sola aplicación Spring Boot, conectada a MySQL.

| Capa | Elementos principales | Responsabilidad |
| --- | --- | --- |
| Presentación | ProductoController y plantillas Thymeleaf con HTML/CSS/JS | Recibir las acciones del usuario y mostrar los resultados. |
| Lógica de negocio | ProductoService | Aplicar las reglas y coordinar las operaciones y transacciones. |
| Acceso a datos | ProductoRepository, Spring Data JPA y MySQL Connector/J | Consultar, guardar y eliminar los productos almacenados en MySQL. |

La clase Producto representará los datos del catálogo y será utilizada por las distintas capas.

El manejo de errores se apoyará en ProductoNoEncontradoException, lanzada por el servicio cuando un producto no exista, y ProductoExceptionHandler, que atenderá esa excepción desde presentación para comunicar el problema al usuario.

La interacción web seguirá el patrón Modelo–Vista–Controlador (MVC). El controlador recibirá las solicitudes del navegador y solicitará las operaciones al servicio. Las vistas Thymeleaf generarán las páginas HTML con los datos proporcionados por el controlador. El modelo comprenderá los datos y las reglas de la aplicación, organizados mediante la entidad, el servicio y el repositorio.

### 3.2. Justificación de las decisiones arquitectónicas

La arquitectura por capas permitirá separar la presentación, la lógica de negocio y el acceso a datos. Cada parte tendrá una responsabilidad definida, lo que facilitará localizar errores, revisar cambios y distribuir el trabajo del equipo.

La lógica de negocio se concentrará en ProductoService para que las operaciones apliquen las mismas reglas independientemente de la pantalla que las solicite. El acceso a MySQL quedará concentrado en ProductoRepository, evitando que los controladores tengan que realizar operaciones de persistencia directamente.

El patrón MVC organizará la interacción web mediante la separación entre los datos de la aplicación, las vistas y los controladores. Esto permitirá modificar la presentación de las pantallas manteniendo las operaciones del catálogo en sus clases correspondientes.

Spring Boot facilitará la configuración y ejecución del proyecto mediante un servidor web integrado. Spring MVC y Thymeleaf permitirán atender las solicitudes y generar páginas HTML dentro de la misma aplicación, una solución adecuada para un catálogo basado en listados y formularios.

Spring Data JPA facilitará las operaciones habituales de persistencia y la correspondencia entre los objetos Java y los registros de MySQL. Esta separación permitirá trabajar con los productos desde el servicio sin incluir allí los detalles de acceso a la base de datos.

El sistema se ejecutará como una sola aplicación conectada a una base de datos. Esta organización es proporcional al alcance del proyecto y simplificará su configuración, integración y ejecución local.

### 3.3. Relaciones y comunicación entre las partes

Las solicitudes que requieran consultar o modificar productos seguirán este recorrido:

Navegador → ProductoController → ProductoService → ProductoRepository → MySQL

ProductoController recibirá la solicitud y los datos enviados por el navegador. Después solicitará la operación correspondiente a ProductoService, que aplicará las reglas de negocio y utilizará ProductoRepository para acceder a los registros.

Los resultados regresarán al controlador a través del servicio. Para mostrar una pantalla, el controlador proporcionará los datos al modelo de la vista y Thymeleaf generará la página HTML que recibirá el navegador. Cuando corresponda actualizar el listado tras una operación, el controlador realizará una redirección.

Las excepciones previstas se comunicarán desde la capa que las detecte y se atenderán en presentación para generar una respuesta comprensible para el usuario.

## 4. Descripción de componentes

El sistema se dividirá en tres componentes lógicos: Presentación web, Gestión de productos y Persistencia de productos. Los tres formarán parte de una sola aplicación.

En esta descripción, las interfaces de salida identificarán los servicios ofrecidos por el componente y las interfaces de entrada los servicios que requiere de otros componentes.

Cada interfaz ofrecida tendrá un identificador único: IW para Presentación web, IG para Gestión de productos e IP para Persistencia de productos. Estos identificadores se utilizarán en la descripción de clases para relacionar las funciones con los servicios que implementan. Cuando otro componente requiera una interfaz, conservará el identificador de su proveedor.

### 4.1. Presentación web

**Nombre:** Presentación web.

**Descripción:** permitirá al usuario consultar y administrar los productos mediante el listado y los formularios. Recibirá las solicitudes del navegador, solicitará las operaciones de negocio y preparará las páginas y los mensajes de respuesta.

**Dependencias con otros componentes:** utilizará los servicios de Gestión de productos para consultar, crear, actualizar y eliminar registros.

**Interfaces de salida — servicios ofrecidos:**

| Identificador | Nombre | Descripción |
| --- | --- | --- |
| IW-01 | Consulta del catálogo | Mostrará el listado de productos mediante `GET /productos`. |
| IW-02 | Registro de productos | Presentará el formulario de creación mediante `GET /productos/nuevo` y recibirá los datos del nuevo producto mediante `POST /productos`. |
| IW-03 | Edición de productos | Presentará los datos actuales mediante `GET /productos/{id}/editar` y recibirá las modificaciones mediante `POST /productos/{id}`. |
| IW-04 | Eliminación individual | Recibirá y atenderá la solicitud de eliminar un producto mediante `POST /productos/{id}/eliminar`. |
| IW-05 | Eliminación seleccionada | Recibirá y atenderá la solicitud de eliminar los productos seleccionados mediante `POST /productos/eliminar-seleccionados`. |

Estas interfaces se ofrecerán mediante los métodos de `ProductoController`: `listar` para IW-01; `mostrarCreacion` y `crear` para IW-02; `mostrarEdicion` y `actualizar` para IW-03; `eliminar` para IW-04; y `eliminarSeleccionados` para IW-05.

Estas interfaces serán utilizadas por el usuario a través del navegador, que enviará las solicitudes HTTP y recibirá las páginas y respuestas de la aplicación.

La ruta inicial `GET /` redirigirá a `/productos`. La selección de todos los registros se realizará en la pantalla y utilizará IW-05 para solicitar su eliminación.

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

**Descripción:** aplicará las reglas del catálogo, comprobará la existencia de los productos y coordinará las operaciones y transacciones. Proporcionará sus resultados a Presentación web.

**Dependencias con otros componentes:** utilizará Persistencia de productos para consultar y modificar los registros almacenados.

**Interfaces de salida — servicios ofrecidos:**

| Identificador | Nombre | Descripción |
| --- | --- | --- |
| IG-01 | Listar productos | Obtendrá el catálogo ordenado por identificador ascendente. Si no hay registros, devolverá una lista vacía. |
| IG-02 | Obtener producto por ID | Obtendrá un producto mediante su identificador o comunicará que no existe. |
| IG-03 | Crear producto | Registrará un producto aplicando las reglas del catálogo y devolverá el producto guardado con su identificador generado. |
| IG-04 | Actualizar producto | Modificará un producto existente aplicando las reglas del catálogo y conservando su identificador. |
| IG-05 | Eliminar producto | Comprobará la existencia del producto y coordinará su eliminación. |
| IG-06 | Eliminar productos seleccionados | Coordinará la eliminación del conjunto solicitado dentro de una sola transacción, evitando un borrado parcial si ocurre un fallo. |

Estas interfaces se ofrecerán mediante los métodos `listar`, `obtenerPorId`, `crear`, `actualizar`, `eliminar` y `eliminarSeleccionados` de `ProductoService`, respectivamente.

Las operaciones aplicarán las reglas definidas en la sección 1. Un producto inexistente se comunicará mediante `ProductoNoEncontradoException`; los argumentos inválidos, mediante `IllegalArgumentException`.

**Interfaces de entrada — servicios requeridos:**

IP-01, IP-02, IP-03, IP-04, IP-05 e IP-06, ofrecidas por Persistencia de productos mediante `ProductoRepository`. Sus nombres y descripciones se encuentran en el apartado 4.3.

**Artefactos:**

- `ProductoService.java`.
- `ProductoNoEncontradoException.java`.
- Modelo compartido `Producto.java`.
- Soporte de transacciones de Spring.

### 4.3. Persistencia de productos

**Nombre:** Persistencia de productos.

**Descripción:** proporcionará acceso a los registros de la tabla `productos`. Realizará las consultas, guardados y eliminaciones solicitados por Gestión de productos.

**Dependencias con otros componentes:** utilizará los servicios de almacenamiento de MySQL para consultar y modificar la tabla `productos`. La entidad `Producto` establecerá la correspondencia entre los objetos Java y los registros.

**Interfaces de salida — servicios ofrecidos:**

| Identificador | Nombre | Descripción |
| --- | --- | --- |
| IP-01 | Consultar productos ordenados | Recuperará los registros con el orden solicitado mediante `findAll(Sort)`. |
| IP-02 | Buscar producto por ID | Buscará un registro mediante `findById(Long)` y devolverá un resultado vacío cuando no exista. |
| IP-03 | Consultar productos por IDs | Recuperará los registros existentes entre los identificadores recibidos mediante `findAllById(Iterable<Long>)`. |
| IP-04 | Guardar producto | Persistirá un producto nuevo o modificado mediante `save(Producto)` y devolverá el producto guardado. |
| IP-05 | Eliminar producto persistido | Borrará el registro recibido mediante `delete(Producto)`. |
| IP-06 | Eliminar conjunto de productos | Borrará los registros recibidos mediante `deleteAll(Iterable<Producto>)`. |

Estas operaciones serán heredadas por `ProductoRepository`, que extenderá `JpaRepository<Producto, Long>`. Gestión de productos interpretará sus resultados y coordinará las transacciones necesarias.

**Interfaces de entrada — servicios requeridos:**

| Nombre | Proveedor | Descripción |
| --- | --- | --- |
| Acceso a MySQL mediante JDBC | MySQL | Permitirá conectarse a la base `gestor_productos` y ejecutar consultas y modificaciones sobre la tabla `productos`, utilizando MySQL Connector/J. |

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

**Figura 4.4.** Componentes del Gestor de Productos, con sus interfaces y la dependencia externa de MySQL. [Fuente editable](diagramas/Gestor%20de%20productos.asta)

## 5. Estructura del proyecto

### 5.1. Árbol de paquetes y archivos previstos

El código Java se organizará bajo el paquete raíz `com.equipo.gestorproductos`. Las plantillas, los recursos estáticos y la configuración se ubicarán en `src/main/resources`.

La estructura prevista será la siguiente.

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

El proyecto base aportó `GestorProductosApplication.java` y `application.properties`. La implementación de presentación incorpora las clases web, las plantillas, los recursos estáticos y el archivo de mensajes de validación.

Las pruebas y los scripts de base de datos completan el árbol del repositorio.

```text
src/
└── test/
    └── java/com/equipo/gestorproductos/
        ├── GestorProductosApplicationTests.java
        ├── controller/
        │   └── ProductoControllerTest.java
        └── service/
            ├── ProductoServiceTest.java
            └── ProductoServiceIntegracionTest.java
sql/
├── 00-crear-base.sql
└── 01-crear-tabla-productos.sql
```

Todos los archivos de estos árboles existen en `develop` en la fecha de esta versión; no queda ningún archivo previsto por crear.

La plantilla `formulario.html` se utilizará para crear y editar productos, ajustando el título, los datos y la acción del formulario según la operación.

### 5.2. Correspondencia entre archivos y componentes

| Componente | Archivos principales |
| --- | --- |
| Presentación web | `controller/ProductoController.java`, `exception/ProductoExceptionHandler.java`, las plantillas `listado.html` y `formulario.html`, los recursos `estilos.css` y `productos.js`, y los mensajes de validación en `messages.properties`. |
| Gestión de productos | `service/ProductoService.java` y `exception/ProductoNoEncontradoException.java`. |
| Persistencia de productos | `repository/ProductoRepository.java`, apoyado en el mapeo de `model/Producto.java`. |

`Producto.java` será el modelo compartido por las distintas capas. El paquete `exception` reunirá la excepción de negocio y su manejador web, cada uno con la responsabilidad indicada en su componente.

`GestorProductosApplication.java` y `application.properties` proporcionarán el arranque y la configuración general de la aplicación.

## 6. Descripción de clases e interfaces Java

### 6.1. Descripción individual según el formato solicitado

Cada clase o interfaz se describe con la misma ficha: tipo, paquete, componente, descripción y responsabilidad, dependencias y relaciones, atributos y operaciones. En la columna «Componente e interfaz de salida», los identificadores **IW-XX**, **IG-XX** e **IP-XX** son las interfaces de salida de Presentación web, Gestión de productos y Persistencia de productos, respectivamente, definidas en la sección 4. Las fichas de `ProductoController` y `ProductoExceptionHandler` son de Fabio; las de `ProductoService`, `ProductoRepository`, `Producto` y `ProductoNoEncontradoException`, de Ramón. Describen el diseño de las clases y no constituyen evidencia de pruebas.

#### ProductoController

| Dato | Definición |
| --- | --- |
| Tipo | Clase. |
| Paquete | `com.equipo.gestorproductos.controller` |
| Componente | Presentación web. |

Recibe las acciones del catálogo, prepara las vistas, convierte y valida la captura, consume `ProductoService` y comunica los resultados mediante formularios, mensajes o redirecciones. Las operaciones de negocio y de persistencia pertenecen al servicio y al repositorio. Se anota con `@Controller` y recibe `ProductoService` por constructor.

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

Concentra la lógica de negocio del catálogo: valida y normaliza el nombre y el precio, comprueba que los productos existan, coordina las operaciones con `ProductoRepository` y define los límites transaccionales. Interpreta los resultados del repositorio (un `Optional` vacío o menos registros de los solicitados). No conoce rutas, plantillas ni mensajes flash. Se anota con `@Service` y `@Transactional` a nivel de clase; `listar` y `obtenerPorId` usan `@Transactional(readOnly = true)`.

**Dependencias y relaciones**

| Clase o interfaz relacionada | Relación y propósito |
| --- | --- |
| `ProductoRepository` | Asociación dirigida mediante el atributo `productoRepository`, inyectado por constructor. Requiere `findAll(Sort)` (Persistencia de productos · IP-01), `findById` (IP-02), `findAllById` (IP-03), `save` (IP-04), `delete` (IP-05) y `deleteAll` (IP-06). |
| `Producto` | Dependencia de uso: es la entidad que se crea, modifica, consulta y devuelve. |
| `ProductoNoEncontradoException` | Dependencia «lanza»: señala un producto inexistente. |
| `Sort` (Spring Data) | Dependencia de uso: define el orden ascendente por ID de `listar`. |
| `ProductoController` | Es usada por el controlador de Fabio, que consume `listar` (IG-01), `obtenerPorId` (IG-02), `crear` (IG-03), `actualizar` (IG-04), `eliminar` (IG-05) y `eliminarSeleccionados` (IG-06). |

**Atributos**

| Nombre | Tipo | Visibilidad | Valor inicial o asignación | Descripción |
| --- | --- | --- | --- | --- |
| `productoRepository` | `ProductoRepository` | `private final` | Inyectado mediante el constructor. | Acceso a los datos de los productos. |
| `NOMBRE_MAX_LONGITUD` | `int` | `private static final` | `100` | Longitud máxima del nombre, tras recortarlo. |
| `PRECIO_MAXIMO` | `BigDecimal` | `private static final` | `new BigDecimal("99999999.99")` | Precio máximo permitido; el mínimo es cero. |
| `PRECIO_ESCALA_MAXIMA` | `int` | `private static final` | `2` | Máximo de decimales del precio, según la escala del valor recibido. |
| `MSG_ID_INVALIDO` | `String` | `private static final` | `"El ID del producto debe ser un número positivo"` | ID nulo o no positivo. |
| `MSG_NOMBRE_OBLIGATORIO` | `String` | `private static final` | `"El nombre es obligatorio"` | Nombre nulo, vacío o solo espacios. |
| `MSG_NOMBRE_LARGO` | `String` | `private static final` | `"El nombre no puede exceder 100 caracteres"` | Nombre de más de 100 caracteres tras recortarlo. |
| `MSG_PRECIO_OBLIGATORIO` | `String` | `private static final` | `"El precio es obligatorio"` | Precio nulo. |
| `MSG_PRECIO_RANGO` | `String` | `private static final` | `"El precio debe estar entre 0 y 99999999.99"` | Precio negativo o mayor que el máximo. |
| `MSG_PRECIO_DECIMALES` | `String` | `private static final` | `"El precio admite como máximo dos decimales"` | Precio con escala mayor que dos. |
| `MSG_SELECCION_VACIA` | `String` | `private static final` | `"Selecciona al menos un producto"` | Selección nula o vacía. |
| `MSG_SELECCION_INVALIDA` | `String` | `private static final` | `"La selección contiene IDs no válidos"` | Elemento nulo o no positivo en la selección. |

**Operaciones**

| Firma completa | Descripción | Componente e interfaz de salida |
| --- | --- | --- |
| `public ProductoService(ProductoRepository productoRepository)` | Inicializa el servicio con el repositorio que Spring administra. | No aplica |
| `public List<Producto> listar()` | Consulta con `findAll(Sort.by(Sort.Direction.ASC, "id"))` (IP-01). Devuelve los productos por ID ascendente; lista vacía si no hay ninguno, nunca nula. Transacción de solo lectura. | Gestión de productos · IG-01 |
| `public Producto obtenerPorId(Long id)` | Valida el ID, lo busca con `findById` (IP-02) y devuelve el producto. Lanza `IllegalArgumentException` si el ID es inválido y `ProductoNoEncontradoException` si no existe. Transacción de solo lectura. | Gestión de productos · IG-02 |
| `public Producto crear(String nombre, BigDecimal precio)` | Valida y recorta el nombre, valida el precio, crea un `Producto` con ID nulo y lo guarda con `save` (IP-04). Devuelve el producto con el ID generado. Lanza `IllegalArgumentException` si el nombre o el precio son inválidos. | Gestión de productos · IG-03 |
| `public Producto actualizar(Long id, String nombre, BigDecimal precio)` | Valida el ID, comprueba que el producto exista, valida nombre y precio, modifica la instancia ya cargada y la guarda con `save` (IP-04). Conserva el ID y nunca crea un producto sustituto. Lanza `IllegalArgumentException` si el ID, el nombre o el precio son inválidos y `ProductoNoEncontradoException` si el producto no existe. | Gestión de productos · IG-04 |
| `public void eliminar(Long id)` | Valida el ID, comprueba que el producto exista con `findById` (IP-02) y lo elimina con `delete` (IP-05). Lanza `IllegalArgumentException` si el ID es inválido y `ProductoNoEncontradoException` si no existe. | Gestión de productos · IG-05 |
| `public void eliminarSeleccionados(List<Long> ids)` | Valida la selección, carga los productos con `findAllById` (IP-03) y los elimina con `deleteAll` (IP-06), todo en una sola transacción. Lanza `IllegalArgumentException` si la selección es vacía o inválida y `ProductoNoEncontradoException` si falta algún ID. Ver «Eliminación múltiple en una sola transacción». | Gestión de productos · IG-06 |
| `private void validarId(Long id)` | Rechaza un ID nulo o menor o igual que cero con `MSG_ID_INVALIDO`. | No aplica |
| `private Producto buscarExistente(Long id)` | Busca con `findById` (IP-02) y lanza `ProductoNoEncontradoException(id)` si el resultado está vacío. | No aplica |
| `private String validarNombre(String nombre)` | Rechaza un nombre nulo o vacío tras `strip()` y uno de más de 100 caracteres, contados en puntos de código como `VARCHAR(100)`. Devuelve el nombre recortado. | No aplica |
| `private BigDecimal validarPrecio(BigDecimal precio)` | Rechaza un precio nulo, con `precio.scale()` mayor que dos o fuera de 0–99999999.99. Devuelve el valor con `setScale(2, RoundingMode.UNNECESSARY)`, que no redondea. | No aplica |
| `private Set<Long> validarSeleccion(List<Long> ids)` | Rechaza una lista nula o vacía y los elementos nulos o no positivos. Devuelve un `LinkedHashSet` sin repetidos, en el orden recibido. | No aplica |

**Reglas comunes**

- **IDs:** deben ser no nulos y positivos. Un ID inválido lanza `IllegalArgumentException` con `MSG_ID_INVALIDO`.
- **Nombre:** se recorta con `strip()` y debe tener de 1 a 100 caracteres. Se guarda ya recortado.
- **Precio:** se verifica `precio.scale()` antes de normalizar. `10.500` y `10.505` se rechazan; `10.5` y `10.50` se aceptan y se guardan como `10.50`. Después se comprueba el rango de 0 a 99999999.99. Nunca se redondea una entrada inválida.
- **Argumentos inválidos:** `IllegalArgumentException` con el mensaje de la constante `MSG_*` correspondiente. Las validaciones se aplican antes de guardar o eliminar.
- **Producto inexistente:** `ProductoNoEncontradoException(id)`, con el mensaje «No se encontró el producto con ID {id}».
- **Orden de comprobación en `actualizar`:** ID, existencia y, por último, nombre y precio. Si los datos son inválidos, no se modifica ni se guarda nada.
- **Transacciones:** toda la clase es transaccional. Las excepciones previstas no son verificadas, por lo que revierten la transacción en la que se lanzan.
- **Errores técnicos de persistencia:** el servicio no los convierte ni los oculta; se propagan a la presentación, que los atiende con un mensaje general sin detalles internos.

**Eliminación múltiple en una sola transacción**

1. Se valida la selección: lista nula o vacía, `MSG_SELECCION_VACIA` («Selecciona al menos un producto»); elemento nulo o no positivo, `MSG_SELECCION_INVALIDA`. Los IDs repetidos se procesan una sola vez.
2. Se cargan los productos con `findAllById` (IP-03).
3. Si se obtienen menos productos que IDs distintos, se lanza `ProductoNoEncontradoException` con el primer ID faltante en el orden recibido. No se ha borrado nada.
4. Se eliminan los productos cargados con `deleteAll` (IP-06) dentro de la misma transacción.

Como la carga y el borrado ocurren en una sola transacción, un fallo en cualquier punto revierte toda la operación y no queda un borrado parcial. `ProductoServiceIntegracionTest` comprueba en MySQL que, si el borrado falla después de ejecutar al menos una eliminación, esas eliminaciones se revierten y los demás productos permanecen en la tabla.

**Llamadas al repositorio, en orden**

| Operación del servicio | Llamadas a `ProductoRepository` | Alternativas |
| --- | --- | --- |
| `listar()` | `findAll(Sort)` | Sin productos: lista vacía. |
| `obtenerPorId(id)` | `findById(id)` | ID inválido: `IllegalArgumentException`, sin consultar. `Optional` vacío: `ProductoNoEncontradoException`. |
| `crear(nombre, precio)` | `save(producto)` | Datos inválidos: `IllegalArgumentException`, sin guardar. |
| `actualizar(id, nombre, precio)` | `findById(id)` y luego `save(producto)` | ID inválido: `IllegalArgumentException`, sin consultar. Inexistente: `ProductoNoEncontradoException`, sin guardar. Datos inválidos: `IllegalArgumentException`, sin guardar. |
| `eliminar(id)` | `findById(id)` y luego `delete(producto)` | ID inválido: `IllegalArgumentException`. Inexistente: `ProductoNoEncontradoException`, sin eliminar. |
| `eliminarSeleccionados(ids)` | `findAllById(ids sin repetidos)` y luego `deleteAll(productos)` | Selección vacía o inválida: `IllegalArgumentException`, sin consultar. Falta algún ID: `ProductoNoEncontradoException`, sin eliminar. Fallo posterior: reversión completa. |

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

No aplica: la interfaz no declara atributos.

**Operaciones**

Origen: todas las operaciones son heredadas de `JpaRepository`; la interfaz no declara ninguna. Se listan las que usa el servicio, con `T = Producto` e `ID = Long`.

| Firma completa | Descripción | Componente e interfaz de salida |
| --- | --- | --- |
| `List<Producto> findAll(Sort sort)` | Recupera todos los productos con el orden indicado; lista vacía si no hay registros. | Persistencia de productos · IP-01 |
| `Optional<Producto> findById(Long id)` | Busca un producto por su clave primaria. Devuelve un `Optional` vacío cuando no existe; el servicio lo interpreta. | Persistencia de productos · IP-02 |
| `List<Producto> findAllById(Iterable<Long> ids)` | Recupera los productos existentes entre los IDs recibidos. Puede devolver menos registros que IDs solicitados; el servicio compara el resultado. | Persistencia de productos · IP-03 |
| `<S extends Producto> S save(S entity)` | Inserta el producto si su ID es nulo (MySQL genera el ID) o actualiza el existente. Devuelve el producto guardado. | Persistencia de productos · IP-04 |
| `void delete(Producto entity)` | Elimina el registro del producto recibido. | Persistencia de productos · IP-05 |
| `void deleteAll(Iterable<? extends Producto> entities)` | Elimina los registros de los productos recibidos dentro de la transacción en curso. | Persistencia de productos · IP-06 |

Las operaciones son públicas por ser miembros de una interfaz. No se requieren métodos personalizados inicialmente. Los fallos técnicos de acceso a datos llegan al servicio como excepciones de Spring y no se convierten en este nivel.

#### Producto

| Dato | Definición |
| --- | --- |
| Tipo | Clase (entidad JPA). |
| Paquete | `com.equipo.gestorproductos.model` |
| Componente | Modelo compartido por Presentación web, Gestión de productos y Persistencia de productos. |

Representa un producto del catálogo y establece la correspondencia con una fila de la tabla `productos` de la base `gestor_productos`. Es un objeto de datos: no valida ni recorta valores, tarea que corresponde al servicio. Se anota con `@Entity` y `@Table(name = "productos")` (Jakarta Persistence). Su estructura coincide con la sección 7 de este documento y con `sql/01-crear-tabla-productos.sql`. Los precios están en MXN y los nombres pueden repetirse.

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
| `id` | `Long` | `private` | `null` hasta guardar; lo genera MySQL con `@Id` y `@GeneratedValue(strategy = GenerationType.IDENTITY)`. | Clave primaria `BIGINT` autoincremental; no editable. |
| `nombre` | `String` | `private` | `null`; lo asigna el servicio ya recortado. Mapeado con `@Column(name = "nombre", nullable = false, length = 100)`. | `VARCHAR(100)`, obligatorio, de 1 a 100 caracteres. |
| `precio` | `BigDecimal` | `private` | `null`; lo asigna el servicio con escala 2. Mapeado con `@Column(name = "precio", nullable = false, precision = 10, scale = 2)`. | `DECIMAL(10,2)`, obligatorio, de 0 a 99999999.99, en MXN. |

**Operaciones**

| Firma completa | Descripción | Componente e interfaz de salida |
| --- | --- | --- |
| `public Producto()` | Crea un producto con todos sus atributos en `null`; JPA lo exige. Es el único constructor. | No aplica |
| `public Long getId()` | Devuelve el ID; `null` si aún no se guardó. | No aplica |
| `public void setId(Long id)` | Asigna el ID. El usuario no puede capturarlo ni modificarlo; el servicio nunca lo asigna a partir de datos del formulario. | No aplica |
| `public String getNombre()` | Devuelve el nombre. | No aplica |
| `public void setNombre(String nombre)` | Asigna el nombre sin validarlo ni recortarlo. | No aplica |
| `public BigDecimal getPrecio()` | Devuelve el precio. | No aplica |
| `public void setPrecio(BigDecimal precio)` | Asigna el precio sin validarlo ni redondearlo. | No aplica |

`equals`, `hashCode` y `toString` no están definidos; se usan los de `Object`.

#### ProductoNoEncontradoException

| Dato | Definición |
| --- | --- |
| Tipo | Excepción (no verificada). |
| Paquete | `com.equipo.gestorproductos.exception` |
| Componente | Gestión de productos. |

Indica que se intentó consultar, modificar o eliminar un producto que no existe. La lanza `ProductoService`; el controlador de Fabio la deja salir y `ProductoExceptionHandler` la convierte en una redirección al listado con su mensaje. Al ser `RuntimeException`, revierte la transacción en la que se lanza.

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

El diagrama general reúne las seis clases del proyecto, con sus atributos, operaciones y relaciones: `ProductoController` y `ProductoExceptionHandler` (Presentación web), `ProductoService` y `ProductoNoEncontradoException` (Gestión de productos), `ProductoRepository` (Persistencia de productos) y el modelo compartido `Producto`. Incluye además `JpaRepository<Producto, Long>` y `RuntimeException` como tipos de los que se heredan operaciones. En `ProductoRepository` se distinguen las operaciones heredadas.

![Diagrama general de clases del Gestor de Productos](diagramas/clases-presentacion.png)

**Figura 6.2.** Diagrama general de clases. [Fuente editable](diagramas/clases-presentacion.asta); el archivo conserva el nombre original, pero contiene el diagrama general de las seis clases.

| Origen | Destino | Relación |
| --- | --- | --- |
| `ProductoController` | `ProductoService` | Asociación dirigida (`productoService`, 1 a 1). |
| `ProductoController` | `Producto` | Dependencia «use». |
| `ProductoController` | `ProductoNoEncontradoException` | Dependencia «propaga». |
| `ProductoExceptionHandler` | `ProductoController` | Dependencia «aplica a». |
| `ProductoExceptionHandler` | `ProductoNoEncontradoException` | Dependencia «atiende». |
| `ProductoService` | `ProductoRepository` | Asociación dirigida (`productoRepository`, 1 a 1). |
| `ProductoService` | `Producto` | Dependencia «use». |
| `ProductoService` | `ProductoNoEncontradoException` | Dependencia «lanza». |
| `ProductoRepository` | `JpaRepository<Producto, Long>` | Generalización (extiende). |
| `ProductoRepository` | `Producto` | Dependencia «gestiona». |
| `ProductoNoEncontradoException` | `RuntimeException` | Generalización (extiende). |

## 7. Diseño de datos

### 7.1. Base de datos y tabla productos

La base de datos `gestor_productos` almacenará el catálogo en la tabla `productos`. Cada fila representará un producto independiente, identificado mediante una clave única y compuesto por su nombre y precio.

La base y la tabla se crean con los scripts `sql/00-crear-base.sql` y `sql/01-crear-tabla-productos.sql`. La configuración `spring.jpa.hibernate.ddl-auto=none` mantendrá la administración del esquema mediante estos scripts.

### 7.2. Diccionario de datos y restricciones

| Campo | Descripción | Tipo en MySQL | Restricciones |
| --- | --- | --- | --- |
| `id` | Identificador único del producto. | `BIGINT` | Clave primaria, obligatoria y autoincremental. Se generará al registrar el producto y se conservará al editarlo. |
| `nombre` | Nombre del producto mostrado en el catálogo. | `VARCHAR(100)` | Obligatorio, de 1 a 100 caracteres después de recortar espacios al principio y al final. Se permitirán nombres repetidos. |
| `precio` | Importe del producto en pesos mexicanos. | `DECIMAL(10,2)` | Obligatorio, entre 0 y 99999999.99, con hasta dos decimales. |

La tabla utilizará `PRIMARY KEY` y `AUTO_INCREMENT` para `id`, y `NOT NULL` para los campos obligatorios. El servidor validará el nombre y el precio antes de guardar, de acuerdo con las reglas del producto. Los precios inválidos se rechazarán sin redondearlos para ajustarlos al límite de decimales. Los importes se mostrarán con dos decimales.

El usuario capturará únicamente el nombre y el precio. El identificador permitirá distinguir los registros incluso cuando compartan el mismo nombre.

### 7.3. Correspondencia entre la tabla y la entidad Producto

La entidad `Producto` representará una fila de `productos`. Sus atributos mantendrán los mismos nombres que las columnas de la tabla.

| Columna | Atributo de Producto | Tipo en Java | Correspondencia |
| --- | --- | --- | --- |
| `id` | `id` | `Long` | Identificador generado por MySQL. Permanecerá sin asignar hasta el registro de un producto nuevo. |
| `nombre` | `nombre` | `String` | Texto obligatorio con longitud máxima de 100 caracteres. |
| `precio` | `precio` | `BigDecimal` | Valor decimal con precisión de 10 dígitos y escala de 2, correspondiente a `DECIMAL(10,2)`. |

El mapeo JPA asociará la entidad con la tabla y establecerá la generación del identificador, la obligatoriedad de los campos, la longitud del nombre y la precisión y escala del precio. `BigDecimal` permitirá representar los importes mediante valores decimales.

`ProductoRepository` utilizará esta correspondencia para consultar y guardar los registros. `ProductoService` aplicará las reglas y coordinará las transacciones, incluida la eliminación múltiple, que se deshará por completo si ocurre un fallo o alguno de los productos solicitados ya no existe.

## 8. Descripción de secuencias

### 8.1. Secuencia de cada caso de uso principal

Los participantes de los diagramas son el usuario, `ProductoController`, `ProductoExceptionHandler`, `ProductoService`,
`ProductoRepository` y MySQL. Las llamadas entre clases Java se muestran con su nombre de método; el acceso a MySQL se muestra
aparte como operación de persistencia. No se representa el funcionamiento interno de Spring.

#### 8.1.1. Consultar productos

**Nombre:** Consultar productos (CU-01, RF-01).

**Descripción:** el usuario entra a la aplicación, que lo redirige a `/productos`. El controlador solicita la lista a
`ProductoService.listar()`, que la obtiene del repositorio ordenada por ID ascendente. El controlador
muestra `productos/listado.html` con los productos. Si no hay productos, el listado muestra «No hay productos registrados».
Si falla la persistencia, se responde con un error general sin detalles internos y sin redirigir de nuevo al listado.

**Diagrama UML:**

![Secuencia de consultar productos](diagramas/Secuencia_ConsultarProductos.png)

**Figura 8.1.1.** Secuencia de consultar productos. [Fuente editable](diagramas/Secuencia_ConsultarProductos.asta)

#### 8.1.2. Crear producto

**Nombre:** Crear producto (CU-02, RF-02).

**Descripción:** el usuario abre `GET /productos/nuevo` y recibe el formulario vacío en modo «crear». Al enviarlo,
el controlador valida el formato y los campos; si fallan, vuelve a mostrar el formulario con los errores y lo capturado,
sin llamar al servicio. Si son válidos, llama a `crear(nombre, precio)`. El servicio valida, recorta el nombre y guarda
mediante el repositorio. Con un `IllegalArgumentException` se muestra el formulario con el mensaje; ante un fallo de
persistencia se comunica un mensaje general sin detalles internos. Si todo sale bien, se redirige a `/productos` con un
mensaje de éxito. Cancelar regresa al listado sin guardar.

**Diagrama UML:**

![Secuencia de crear producto](diagramas/Secuencia_CrearProducto.png)

**Figura 8.1.2.** Secuencia de crear producto. [Fuente editable](diagramas/Secuencia_CrearProducto.asta)

#### 8.1.3. Editar producto

**Nombre:** Editar producto (CU-03, RF-03).

**Descripción:** el usuario abre `GET /productos/{id}/editar`. El controlador obtiene el producto con `obtenerPorId(id)`
y muestra el formulario precargado en modo «editar». Al enviarlo, el controlador valida el formato y llama a
`actualizar(id, nombre, precio)`. El servicio comprueba que el producto exista, valida y guarda conservando el ID.
Si el producto no existe, el servicio lanza `ProductoNoEncontradoException` y `ProductoExceptionHandler` redirige al
listado con «No se encontró el producto con ID {id}». Los datos inválidos y los fallos de persistencia se tratan como en
la creación. Cancelar regresa al listado sin guardar.

**Diagrama UML:**

![Secuencia de editar producto](diagramas/Secuencia_EditarProducto.png)

**Figura 8.1.3.** Secuencia de editar producto. [Fuente editable](diagramas/Secuencia_EditarProducto.asta)

#### 8.1.4. Eliminar producto

**Nombre:** Eliminar producto (CU-04, RF-04).

**Descripción:** el usuario elige eliminar en una fila y confirma; si cancela, no se envía la operación.
El controlador recibe `POST /productos/{id}/eliminar` y llama a `eliminar(id)`. El servicio comprueba que el producto
exista y lo elimina mediante el repositorio. Si no existe, `ProductoExceptionHandler` redirige al listado con el mensaje
correspondiente. Un ID inválido o un fallo de persistencia se atienden en el controlador, que redirige al listado con un mensaje de error.
Si todo sale bien, se redirige a `/productos` con un mensaje de éxito.

**Diagrama UML:**

![Secuencia de eliminar producto](diagramas/Secuencia_EliminarProducto.png)

**Figura 8.1.4.** Secuencia de eliminar producto. [Fuente editable](diagramas/Secuencia_EliminarProducto.asta)

#### 8.1.5. Eliminar seleccionados

**Nombre:** Eliminar seleccionados, incluida la selección total (CU-05, CU-06 y CU-07; RF-05, RF-06 y RF-07).

**Descripción:** el usuario marca casillas de productos, o la casilla del encabezado para seleccionarlos todos (RF-06),
lo cual ocurre en el navegador. Eliminar todos (RF-07) usa este mismo recorrido con todos los productos marcados.
Sin selección se muestra «Selecciona al menos un producto» y no se elimina nada. Con selección, el usuario confirma
(si cancela, no se envía la operación) y el controlador llama a `eliminarSeleccionados(ids)`. El servicio trabaja en una
sola transacción: procesa los IDs repetidos una sola vez, comprueba que existan todos con `findAllById` y los elimina con `deleteAll`.
Si falta alguno o falla la persistencia, se revierten todos los cambios y no se elimina ninguno. Si todo sale bien, se
redirige a `/productos` con un mensaje de éxito.

**Diagrama UML:**

![Secuencia de eliminar seleccionados, que incluye seleccionar todos y eliminar todos](diagramas/Secuencia_EliminarSeleccionados.png)

**Figura 8.1.5.** Secuencia de eliminar seleccionados, que incluye seleccionar todos y eliminar todos. [Fuente editable](diagramas/Secuencia_EliminarSeleccionados.asta)

> Estas secuencias documentan el diseño inicial a partir de los contratos acordados. Se actualizarán después de implementar
> y comprobar los recorridos.

## 9. Descripción de caso de uso

### 9.1. Escenarios de demostración

Los datos son de ejemplo y pueden cambiarse al grabar.

| N.º | Escenario              | Pasos                                                                               | Resultado esperado                                                                                    | Requisito                  |
|-----|------------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|----------------------------|
| 1   | Listado                | Entrar a la aplicación.                                                             | Se muestra la tabla de productos por ID ascendente, con botones y casillas.                           | RF-01                      |
| 2   | Creación               | Pulsar «Nuevo producto», capturar un nombre y un precio válidos y guardar.          | Se vuelve al listado con un mensaje de éxito y el producto aparece con su ID.                         | RF-02                      |
| 3   | Edición                | Pulsar editar en una fila, cambiar nombre o precio y guardar.                       | Se vuelve al listado con un mensaje de éxito y el ID no cambia.                                       | RF-03                      |
| 4   | Eliminación individual | Pulsar eliminar en una fila y confirmar.                                            | Se vuelve al listado con un mensaje de éxito y el producto desaparece.                                | RF-04                      |
| 5   | Selección parcial      | Marcar algunos productos, pulsar «Eliminar seleccionados» y confirmar.              | Desaparecen solo los productos marcados.                                                              | RF-05                      |
| 6   | Selección total        | Marcar la casilla del encabezado, pulsar «Eliminar seleccionados» y confirmar.      | Se marcan todas las filas y, al confirmar, el listado queda vacío con «No hay productos registrados». | RF-06, RF-07               |
| 7   | Cancelación            | Iniciar una eliminación y cancelar la confirmación; también cancelar un formulario. | No se elimina ni se guarda nada.                                                                      | RF-02, RF-03, RF-04, RF-05 |
| 8   | Sin selección          | Pulsar «Eliminar seleccionados» sin marcar productos.                               | Se muestra «Selecciona al menos un producto» y no se elimina nada.                                    | RF-05                      |
| 9   | Validación fallida     | Crear un producto con un precio inválido (por ejemplo, con más de dos decimales).   | El formulario muestra el error, conserva lo capturado y no se guarda el producto.                     | RF-02                      |
| 10  | Producto inexistente   | Intentar editar o eliminar un producto que ya no existe.                            | Se vuelve al listado con «No se encontró el producto con ID {id}».                                    | RF-03, RF-04               |

### 9.2. Enlace al video de ejecución

Pendiente. El video y su enlace se agregarán cuando la aplicación funcione y los recorridos se hayan comprobado contra el código.