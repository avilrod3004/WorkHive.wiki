Según el análisis de la fase 4, atendiendo a los cambios a hacer:

1. **Movimiento del foco mediante teclado**: 

Añadir la propiedad tabIndex con valor 0 para que el elemento sea accesible cuando el usuario navega con la tecla `Tab` . En el desplegable del listado de usuarios que participan en un proyecto y los hexágonos de los proyectos y las tareas. Para el botón para cambiar el modo de la página, usar en vez de div, la etiqueta button.
![imagen boton modo](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/boton_modo_no_accesible.png)
![imagen boton modo accesible](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/boton_modo_accesible.png)

En los hexágonos de los proyectos y las tareas eran accesibles por teclado, pero no se visualizaba correctamente el foco. Para solucionarlo he añadido un div que contiene las etiquetas del hexágono. Ejemplo del componente de los hexágonos de los proyectos:

![imagen hexagonos](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/hexagonos_no_accesibles.png)
![imagen hexagonos accesibles](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/hexagonos_accesibles.png)

2. **Contraste**

Oscurecer los grises de los botones de los modales.

![imagenes contraste botones de los modales](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/contraste_botones.png)
![imagenes contraste botones de los modales accesibles](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/correccion_contraste_botones.png)

Y cambiar el color de los mensajes de error de los inputs de los formularios:

![](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/contraste_errores.png)
![](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/contraste_errores_2.png)

Corrección:

![](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/correccion_contraste_errores.png)
![](https://github.com/avilrod3004/WorkHive/blob/332c6760bc45595ec500e2b2cc6a03d066c7b250/wiki_images/accesibilidad_avilrod/correccion_contraste_errores_2.png)


3. **Etiquetado de los controles de formulario y Controles de formulario sin etiquetar: Separar los `<label>` de los `<input>` y utilizar atributos “aria”.**

  Se ha añadido  el id para enlazar el label con el input, sin necesidad de usar aria-label, por ejemplo:

  ![imagen id](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/id.png)
  ![imagen id2](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/id2.png)

4. **Idioma declarado e idioma real: Establecer el idioma en “es”.**

  Se ha modificado en index.html el lang a español:

  ![imagen en](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/en.png)
  ![imagen es](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/es.png)

5. **Enlace sin dirección proporcionada: Cambiar la etiqueta de <a> a <button> y modificar el CSS para mantener el estilo actual.**

  Se ha cambiado los enlaces puestos incorrectamente por botones una vez aclarada la funcionalidad, por ejemplo:

  ![imagen enlace](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/a.png)
  ![imagen boton](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/button.png)