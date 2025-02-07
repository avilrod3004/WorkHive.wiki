### SEO On-page

Se añaden metaetiquetas dinámicas gracias a React Helmet. En este caso se añaden la etiqueta \<title\> y la etiqueta \<meta\> que funciona como una meta-descripción para las diversas páginas del proyecto:  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-01.png)

La implementación de las URLs amigables no se realizará debido a la alta implicación que eso conlleva para lograr la integración, ya que habría que modificar una gran parte de las peticiones del backend, los esquemas de la base de datos y cómo se obtiene la información en el frontend; sin embargo, para poder lograr implementarlo habría que seguir los siguientes pasos:

* Añadir en los esquemas el campo “slug” único.  
* En la petición de creación añadir que el “slug” se cree de forma dinámica en base a la propiedad “nombre”. Habría que comprobar que el slug no existe previamente y en caso de existir habría que añadirle valores adicionales de forma automática.  
* Crear en cada repositorio un método para obtener el elemento que sea acorde al slug.  
* Crear en cada controlador una petición para obtener el elemento que sea acorde al slug pasado.  
* Cambiar todas las peticiones del controlador que se obtienen sus resultados mediante id para que sean realizables también mediante el slug.

También se utiliza React Router para el manejo de rutas de la aplicación.  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-02.png)

Añadimos palabras clave en el proyecto:  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-03.png)

### SEO Técnico

Creamos un sitemap dinámico de la aplicación:  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-04.png)

Si entramos a \<url base del backend\>/sitemap.xml encontraremos el siguiente XML generado:  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-05.png)

También creamos una petición para poder crear el archivo “robots.txt”.  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-06.png)

Activamos la compresión GZip:  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-07.png)

### SEO Off-page

Vamos a establecer una estrategia de backlinks:

1. Crea en primer lugar contenido que sea valioso y atractivo para los usuarios que esté relacionado con la página (tutoriales, blogs, guías, estudios de caso).  
2. Realiza colaboraciones, participa en comunidades y que ciertos invitados hablen de tu proyecto.  
3. Promociona el contenido que has creado en redes sociales, boletines u otras plataformas de visualización.  
4. Realiza la monitorización y ajusta dependiendo de los datos recibidos.

Una forma para poder realizar la monitorización de los cambios de SEO es utilizando Google Search Console, para ello introduciremos nuestra URL.  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-08.png)

Posteriormente añadiremos el archivo que se genera a nuestro proyecto para que se realicen las estadísticas.

Cuando ya tenemos nuestro proyecto en funcionamiento podremos ver las estadísticas que nos muestra en base a las interacciones de los usuarios.
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-09.png)

### Evaluación del SEO

Antes de empezar a realizar los cambios de SEO podemos encontrar los siguientes parámetros:

![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-10.png)

Después de todos los cambios realizados de SEO a lo largo de esta fase podemos ver los siguientes resultados:  
![](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_angel/accesibilidad-fase08-11.png)

Como podemos observar hemos logrado alcanzar el 100% de SEO en nuestra página web.