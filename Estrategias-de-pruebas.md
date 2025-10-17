La estrategia de pruebas se centró en asegurar el correcto funcionamiento de las **operaciones CRUD** implementadas en el Mínimo Producto Viable (MVP), cubriendo tanto la interfaz de usuario (*Frontend*) como la lógica de negocio y los *endpoints* del *Backend*.

## Metodología y Tipos de Pruebas

Se adoptó una metodología de **Pruebas Automatizadas** utilizando **Jest** como *framework* principal. Las pruebas se clasifican y nombran de la siguiente manera:

1.  **Pruebas Unitarias de Componentes (Frontend):**
    * **Propósito:** Verificar que los componentes de React (`Historial`, `MainPage`, `SeleccionHistorial`) se rendericen correctamente, manejen su estado interno y respondan a las interacciones básicas del usuario.
    * **Prueba Específica (Ejemplo):** **`Prueba de Renderizado y Estado Inicial`**. Por ejemplo, verificar que el componente `Historial` muestre el título y los *inputs* de filtro.

2.  **Pruebas de Integración de Servicios (Frontend - API Mocking):**
    * **Propósito:** Verificar que los componentes de React interactúen correctamente con la API REST (simulando, o *mockeando*, las respuestas de `axios`).
    * **Prueba Específica (Ejemplo):** **`Prueba de Conectividad y Manejo de Datos`**. Por ejemplo, verificar que el componente `Historial` realiza la llamada `GET` al cargar, y que muestra los datos de la lista de audios o un mensaje de error si la llamada falla.

3.  **Pruebas Unitarias de Controladores (Backend):**
    * **Propósito:** Verificar el correcto funcionamiento de las funciones de la lógica de negocio en Node.js (controladores), aislando la prueba del entorno externo mediante *mocks*.
    * **Prueba Específica (Ejemplo):** **`Prueba de Lógica y Validaciones`**. Por ejemplo, verificar que la función `newAudio` devuelva un código 400 si faltan los parámetros requeridos.

4.  **Pruebas de Integración de Persistencia (Backend - DB/S3 Mocking):**
    * **Propósito:** Verificar que los controladores interactúen correctamente con las capas de persistencia y servicios externos (base de datos, S3), simulando estas interacciones con *mocks*.
    * **Prueba Específica (Ejemplo):** **`Prueba de Persistencia CRUD`**. Por ejemplo, verificar que la función `deleteAudio` ejecute la instrucción de eliminación en la base de datos simulada y devuelva el código 200 de éxito.

## Herramientas Empleadas

El proceso se basa en el siguiente conjunto de herramientas:

* **Jest (Framework Principal):** Utilizado para la ejecución de todas las pruebas.
* **React Testing Library:** Empleada junto con Jest para probar los componentes de React, simulando las interacciones del usuario.
* **Simulación (Mocking):** Se utiliza la capacidad de *mocking* de Jest para simular las llamadas HTTP (`axios`) desde el *Frontend* y simular las interacciones con la base de datos y servicios externos (S3, *fs*).

## Cobertura de Pruebas (Funcionalidades CRUD)

La cobertura se centró en asegurar que las siguientes funcionalidades esenciales del MVP fueran validadas por las pruebas definidas anteriormente:

* **Creación (C):** Flujo de **Agregar nuevo audio** (`MainPage` y `newAudio`).
* **Lectura (R):** **Listado** y **Filtrado** (`Historial`, `historial`, `filterAudios`).
* **Actualización (U):** **Corrección de transcripción** (`SeleccionHistorial` y `updateTranscription`).
* **Eliminación (D):** **Borrar audio/transcripción** (`SeleccionHistorial` y `deleteAudio`).

Las pruebas también validan el manejo de las validaciones de *input* (ej. filtros de fecha) y los mensajes de error (*error handling*) en ambas capas.
