Según el análisis de la fase 4, atendiendo a los cambios a hacer:

- Etiquetado de los controles de formulario y Controles de formulario sin etiquetar: Separar los <label> de los <input> y utilizar atributos “aria”.
Se ha añadido  el id para enlazar el label con el input, sin necesidad de usar aria-label, por ejemplo:
![]()
![]()

- Idioma declarado e idioma real: Establecer el idioma en “es”.
Se ha modificado en index.html el lang a español:
![]()
![]()

- Enlace sin dirección proporcionada: Cambiar la etiqueta de <a> a <button> y modificar el CSS para mantener el estilo actual.
Se ha cambiado los enlaces puestos incorrectamente por botones una vez aclarada la funcionalidad, por ejemplo:
![]()
![]()