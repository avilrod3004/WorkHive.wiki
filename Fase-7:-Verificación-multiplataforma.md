# Probar la visualización del sitio en navegadores modernos como Chrome, Firefox y Edge.

Realizando pruebas con un SO Ubuntu con los navegadores Chrome y Firefox, se detecta fallo de rendimiento en Firefox (carga más lento):

![Chrome](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/chrome.png)
![Firefox](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/firefox.png)

Además se han hecho pruebas en [BrowserStack](https://www.browserstack.com/) para probar otros navegadores (Edge) desde otros dispositivos (mac) dando buen resultado. También se probó en Chrome desde el simulador:

![Edge](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/edge.png)
![Chrome](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/chrome2.png)
![Chorme](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/Captura%20desde%202025-02-06%2019-53-13.png)

# Verificar su funcionamiento en dispositivos móviles y tabletas (diseño responsive).

En [BrowserStack](https://www.browserstack.com/) también se simulo el uso de móvil y diferentes resoluciones simulando una tablet:

![movil](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/movil.png)
![movil](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/movil2.png)
![resolucion](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/resolucion.png)
![resolucion](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/resolucion1.png)
![resolucion](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/resolution.png)
![resolucion](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/resolution1.png)


Apurando con DevTools para ver que funciona el responsive:

![responsive](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/responsive.png)
![responsive](https://github.com/avilrod3004/WorkHive/blob/main/wiki_images/accesibilidad_msanlub/multiplataforma/responsive1.png)

# Comprobar su compatibilidad con tecnologías asistivas como lectores de pantalla o magnificadores.

Usando la tecnología asistida integrada en Linux de lector de pantalla Orca, se ha probado a activarlo y navegar por la web:

[Vídeo usando Orca](https://www.youtube.com/watch?v=jjqDuRGNgVI)


En general se visualiza correctamente la web en varios navegadores, notando que le cuesta un poco mas en Firefox. En cuanto a dispositivo móvil o tablet, hay que ajustar algunas cosas pero por general es lo esperado. Con la accesibilidad y probando con el lector de pantalla funciona bien aunque se podría ajustar un poco más sobre todo cuando carga la web.