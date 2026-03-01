# 🍕 Análisis Semiótico — Publicidad Callejera Domino's Pizza

Este proyecto es una herramienta web educativa e interactiva diseñada para la asignatura **Semiótica de la Imagen (Semana 1)**. Permite a los estudiantes realizar un análisis semiótico profundo de un afiche publicitario de Domino's Pizza exhibido en la ciudad de Nueva York.

---

## 📋 Descripción del Proyecto

La aplicación proporciona una interfaz inmersiva donde los estudiantes pueden explorar diferentes signos semióticos interactuando directamente con la imagen publicitaria. A través de *hotspots* (puntos interactivos), glosarios y cuestionarios, el alumno puede desglosar el anuncio en sus componentes fundamentales:

* **Semántica**
* **Sintáctica**
* **Pragmática**
* **Signo** (Ícono, Símbolo, Índice)
* **Significación**
* **Ruido / Entorno**

---

## ✨ Características Principales

* **Banner de Estudiante Integrado:** Permite al usuario ingresar su nombre y correo electrónico para personalizar su actividad.
* **Barra de Búsqueda:** Funcionalidad para buscar términos específicos dentro del contenido de la clase.
* **Escenario Interactivo (Stage):** Visualizador de imágenes con *hotspots* animados que revelan información contextual al hacer clic.
* **Panel de Leyendas:** Filtros visuales codificados por colores para identificar rápidamente las categorías de análisis semiótico.
* **Glosario Dinámico:** Tarjetas informativas con los conceptos clave de la semiótica visual.
* **Gráficos Estadísticos:** Integración con `Chart.js` para visualizar datos relevantes del análisis.
* **Quiz Interactivo:** Evaluación integrada con retroalimentación en tiempo real (respuestas correctas/incorrectas) y cálculo de puntuación final.
* **Exportación y Envío:** Botones dedicados para generar un PDF de la actividad o enviar los resultados directamente al docente vía correo electrónico.

---

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica del contenido.
* **CSS3:** Estilos avanzados, diseño responsivo (Grid y Flexbox), variables CSS (`:root`), animaciones (`@keyframes`) y optimización para impresión (`@media print`).
* **JavaScript (Requerido):** Lógica para la interactividad (manejo de modales, quiz, hotspots). *Nota: El esqueleto de la UI está preparado en el HTML/CSS.*
* **Librerías Externas:** * [Chart.js](https://www.chartjs.org/) (v4.4.1) para la renderización de gráficos.
    * [Google Fonts](https://fonts.google.com/) (Bebas Neue, Nunito) para la tipografía.

---

## 🚀 Instalación y Uso

Este proyecto no requiere de un servidor backend complejo ni de procesos de compilación (build steps) para su visualización básica.

1. **Clonar el repositorio** o descargar los archivos fuente.
2. Asegurarte de tener conexión a internet (para cargar las fuentes de Google y la librería Chart.js desde su CDN).
3. Abrir el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).
4. Para la funcionalidad completa de envío de correos y generación de PDF, asegúrate de enlazar tu archivo `script.js` correctamente.

---

## 🎓 Información Académica

* **Curso:** Semiótica de la Imagen
* **Destinatario de las evaluaciones:** Docente (Correo predeterminado: `c12139@utp.edu.pe`)