**Objetivo:** Identificar problemas de accesibilidad en páginas web existentes o en partes del proyecto asignado.

### **Tareas:**

* Seleccionar una página web para analizar.  
* Utilizar herramientas automáticas como WAVE, Lighthouse o TAW para detectar problemas técnicos.  
* Realizar pruebas manuales para verificar aspectos no detectables automáticamente, como etiquetas semánticas correctas o textos alternativos descriptivos.  
* Documentar los problemas encontrados:  
  * Tipo de problema (contraste, navegación, etiquetas, etc.).  
  * Ubicación exacta dentro del sitio.  
  * Impacto en la experiencia del usuario.

**Entrega:** Informe parcial con los resultados del análisis inicial.  
---

Realizando el informe mediante TAW de varias pantallas tenemos los siguientes resúmenes.

![][image1]![][image2]![][image3]

Los problemas que podemos encontrar son los siguientes:

* **Idioma declarado e idioma real:** Se establece el idioma “en” pero la página web se muestra en otro idioma. Se encuentra en el index.  
* **Cambio de foco con el evento 'onfocus':** Algunos elementos no tienen cambio visual cuando se hace foco en ellos. Se encuentra en el desplegable de la pantalla de tablero y en los hexágonos de la aplicación.  
* **Movimiento del foco mediante teclado:** No se puede navegar entre todos los elementos de la página web. Se encuentra en el botón de cambio de modo claro a modo oscuro (y viceversa) y el desplegable de los miembros del equipo del tablero.  
* **Etiquetado de los controles de formulario y Controles de formulario sin etiquetar:** No se establecen de forma adecuada las etiquetas que conforman los formularios, por lo que a nivel de accesibilidad no se encuentran. Esto sucede cuando encuentra un input dentro de un label (si en vez de un input es un select este error no sucede).  
* **Contraste:** Hay error de contraste en los botones de confirmación de los formularios, en el mensaje de loading en el modo oscuro. También hay error de contraste en los errores de los formularios.  
* **Enlace sin dirección proporcionada:** En la página de la tarea, el botón para añadir comentarios es un enlace que no tiene la dirección proporcionada.