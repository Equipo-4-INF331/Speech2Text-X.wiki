# Entrega 1

Para el desarrollo del Mínimo Producto Viable (MVP) de Speech2Text X, se ha seleccionado un *stack* tecnológico basado en JavaScript, garantizando eficiencia y compatibilidad.

## Tecnologías y Herramientas de Desarrollo

El desarrollo se realiza con un *stack* moderno de código abierto:

* **Frontend:** Se utiliza **React** para construir la interfaz de usuario, incluyendo el Panel de Control y las vistas detalladas de las transcripciones. Su arquitectura basada en componentes facilita un desarrollo modular y enfocado en la usabilidad.
* **Backend:** La lógica de negocio y la gestión de la API REST se manejan con **Node.js y Express**. Esta combinación es eficiente para manejar las operaciones CRUD definidas para las transcripciones (crear, listar, editar, eliminar).
* **Control de Versiones y Flujo:** Se emplea **Git y GitHub** para la colaboración. El flujo de trabajo **GitFlow** se adopta para mantener un repositorio ordenado, separando el desarrollo de la producción.
* **Gestión de Proyectos:** **JIRA** se utiliza para la gestión ágil, aplicando la metodología **Kanban** para la planificación, estimación y seguimiento de las tareas y sus respectivas Historias de Usuario.
* **Entorno de Desarrollo:** El equipo utiliza **VS Code** como entorno de desarrollo.

## Relación con el Proceso de Pruebas y Aseguramiento de Calidad

El aseguramiento de calidad se integra desde el inicio, con una herramienta central y el soporte del resto del *stack*:

* **Jest (Herramienta Principal de Testing):** Jest es el *framework* principal elegido. Se utiliza tanto en el *Frontend* como en el *Backend*.
    * En **Node.js/Express**, Jest se aplica para realizar pruebas **Unitarias** a las funciones de servicio y validaciones, y pruebas de **Integración** para verificar que los *endpoints* de la API (para el CRUD de transcripciones) respondan correctamente.
    * En **React**, Jest verifica que los componentes de la interfaz de usuario se rendericen y se comporten como se espera.
* **React y Modularidad:** La naturaleza de componentes de React facilita la escritura de pruebas unitarias aisladas, asegurando que cada elemento (como la lista de audios o el botón de edición) funcione correctamente antes de ser integrado.
* **GitHub para la Integración Continua:** Aunque el proceso completo de CI se verá en entregas futuras, la base en GitHub permite que las pruebas de Jest se integren automáticamente con la plataforma (usando herramientas como GitHub Actions), ejecutándose en cada cambio para garantizar que el código que se fusione mantenga la calidad requerida.

En síntesis, la elección de Jest es crucial, ya que permite la cobertura de pruebas en las capas Frontend y Backend, validando el funcionamiento de todas las operaciones CRUD implementadas.