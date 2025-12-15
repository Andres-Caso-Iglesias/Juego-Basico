# Juego Básico JavaScript

## Descripción General
Este proyecto consiste en una aplicación web interactiva desarrollada con tecnologías estándar (HTML, CSS y JavaScript). El objetivo principal es ofrecer una plataforma de minijuegos lógicos y matemáticos diseñados para poner a prueba las habilidades del usuario en diferentes áreas cognitivas. La aplicación gestiona el estado del juego, incluyendo la puntuación y la selección de personajes, proporcionando una experiencia de usuario fluida y responsiva.

## Características Principales
*   **Selección de Personajes y Modos de Juego**: Tres modos de juego distintos asociados a diferentes personajes, cada uno con su propia lógica y desafíos.
*   **Sistema de Puntuación**: Mecanismo de seguimiento de aciertos y fallos en tiempo real, con condiciones de victoria y derrota definidas.
*   **Interfaz Responsiva**: Diseño adaptable a diferentes tamaños de pantalla utilizando Bootstrap 5.
*   **Interactividad Dinámica**: Manipulación del DOM y gestión de eventos para una experiencia de usuario reactiva.

## Tecnologías Utilizadas
Este proyecto ha sido construido utilizando las siguientes tecnologías:
*   **HTML5**: Para la estructura semántica y el contenido.
*   **CSS3**: Para el diseño visual y la personalización de estilos.
*   **JavaScript (ES6+)**: Para la lógica de programación, control de flujo y manipulación del DOM.
*   **Bootstrap 5**: Framework CSS para el diseño responsivo y componentes de interfaz.

## Instalación y Despliegue
Al tratarse de una aplicación basada en tecnologías web estándar, no requiere un proceso de instalación complejo ni dependencias de servidor para su ejecución local.

1.  **Clonar el Repositorio**:
    Descargue el código fuente o clone el repositorio en su máquina local.
2.  **Verificar Estructura de Archivos**:
    Asegúrese de que el directorio del proyecto contenga los siguientes archivos y carpetas:
    *   `main.html`
    *   `script.js`
    *   `styles.css`
    *   `img/` (Directorio de recursos gráficos)
3.  **Ejecución**:
    Abra el archivo `main.html` en cualquier navegador web (Google Chrome, Mozilla Firefox, Microsoft Edge, etc.).

## Instrucciones de Uso
1.  **Inicio**: Al cargar la aplicación, seleccione uno de los tres personajes disponibles haciendo clic en su imagen correspondiente.
2.  **Desafío**: Se presentará un problema lógico o matemático en el panel inferior, dependiendo del personaje seleccionado:
    *   **Caballero**: Completar palabras con letras faltantes (tipo ahorcado).
    *   **Elfo**: Resolver operaciones matematicas (sumas).
    *   **Mago**: Resolver acertijos (en plan esfinge).
3.  **Interacción**: Introduzca la respuesta en el campo de texto y pulse el botón de **"Comprobar"**.
4.  **Progreso**: El sistema evaluará la respuesta. Un acierto incrementará la puntuación, mientras que un fallo la reducirá.
5.  **Finalización**: El juego concluye al alcanzar 10 aciertos (Victoria) o al descender a -10 puntos (Derrota).

## Estructura del Proyecto
La organización del código fuente es la siguiente:

*   `main.html`: Punto de entrada de la aplicación. Define la estructura HTML y enlaza los recursos necesarios.
*   `script.js`: Contiene la lógica de negocio. Incluye funciones para la selección de juegos, generación aleatoria de preguntas y validación de respuestas.
*   `styles.css`: Hoja de estilos personalizada que complementa las clases de Bootstrap.
*   `img/`: Directorio que almacena los activos gráficos utilizados en la interfaz.

