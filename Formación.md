# Express.js

Express.js es un framework minimalista y flexible para Node.js que facilita la creación de aplicaciones web y APIs. Proporciona un conjunto robusto de características para el desarrollo web y móvil, incluyendo un sistema de enrutamiento eficiente y la capacidad de gestionar middleware, lo que permite añadir funcionalidades adicionales a las aplicaciones de manera sencilla.
##Principales ventajas de usar Express.js:

### Simplicidad y Facilidad de Uso

Express.js tiene una curva de aprendizaje suave y una sintaxis minimalista que permite a los desarrolladores poner en marcha rápidamente sus aplicaciones web.

### Flexibilidad

A diferencia de otros frameworks más restrictivos, Express.js permite a los desarrolladores tomar decisiones arquitectónicas y elegir las herramientas que mejor se adapten a sus proyectos.

### Gran Comunidad y Ecosistema

Express.js cuenta con una comunidad activa y una amplia gama de complementos y middleware desarrollados por terceros, lo que facilita la integración de características adicionales en tu aplicación.
###Rendimiento
Express.js es conocido por su rendimiento rápido y eficiente, lo que lo convierte en una elección popular para aplicaciones web de alto rendimiento.

### Parte de la Stack MEAN

Express.js es el framework de elección en cada stack representado con la E en cualquiera de los stacks, como MERN, MEAN, etc.

### Escalabilidad

Express.js ha demostrado ser muy escalable a lo largo de los años debido al número de grandes empresas que utilizan el framework en su servidor diariamente.

### Compatible con el Motor V8 de Google

Express.js es compatible con muchos paquetes del motor V8 de Google, lo que hace que el framework sea muy potente para construir y desplegar aplicaciones en tiempo real, colaborativas y basadas en la red a nivel empresarial.

### Pruebas

La principal ventaja de utilizar ExpressJS es la facilidad de prueba de la plataforma. Ofrece todas las herramientas necesarias que ayudan a facilitar el proceso de prueba.

### Enrutado y Mejor Organización del Código

Express.js permite definir rutas para manejar solicitudes HTTP de forma eficiente, desde las más simples hasta las más complejas.

### Uso de Middlewares

Express.js dispone de una amplia variedad de middlewares (tanto oficial como de terceros) para añadir funcionalidades como análisis de JSON, gestión de cookies, autenticación y autorización, manejo de archivos estáticos, entre otros.

## Configuración inicial de Express.js:

### 1. Instalación de Node.js y npm:

Asegúrate de tener Node.js y npm instalados en tu sistema. Puedes verificarlo ejecutando node -v y npm -v en tu terminal.

### 2. Inicializar un proyecto Node.js:

En tu terminal, navega al directorio donde deseas crear tu proyecto y ejecuta:
`npm init -y`
Esto creará un archivo package.json con la configuración predeterminada.

### 3. Instalar Express.js:

Ejecuta el siguiente comando para instalar Express.js como dependencia:

`npm install express`

### 4. Crear el archivo principal de la aplicación:

Crea un archivo llamado app.js y añade el siguiente código básico:

```
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
res.send('¡Hola, mundo!');
});

app.listen(port, () => {
console.log(`Aplicación escuchando en http://localhost:${port}`);
});
```

Este código configura una aplicación Express que responde con "¡Hola, mundo!" cuando se accede a la ruta raíz (/).

### 5. Ejecutar la aplicación:

En la terminal, inicia la aplicación con:
`node app.js`
Ahora, si visitas `http://localhost:3000` en tu navegador, deberías ver el mensaje "¡Hola, mundo!".

## Generar rutas básicas en Express.js:

Las rutas en Express determinan cómo responde la aplicación a las solicitudes HTTP en diferentes puntos finales. Puedes definir rutas para diversos métodos HTTP (GET, POST, PUT, DELETE, etc.) de la siguiente manera:

### 1. Ruta GET básica:

```
app.get('/ruta-ejemplo', (req, res) => {
res.send('Respuesta a una solicitud GET en /ruta-ejemplo');
});
```

### 2. Ruta POST básica:

```
app.post('/ruta-ejemplo', (req, res) => {
res.send('Respuesta a una solicitud POST en /ruta-ejemplo');
});
```

### 3. Uso de parámetros en las rutas:

```
app.get('/usuarios/:id', (req, res) => {
const userId = req.params.id;
res.send(`Usuario con ID: ${userId}`);
});
```

Aquí, `:id` es un parámetro de ruta que puedes acceder mediante `req.params.id`.

### 4. Manejo de todas las solicitudes HTTP en una ruta:

```
app.all('/todas-las-solicitudes', (req, res) => {
res.send('Respuesta a cualquier solicitud HTTP en /todas-las-solicitudes');
});
```

Además, puedes utilizar `express.Router` para crear rutas modulares y manejables, especialmente útil en aplicaciones más grandes.

## ¿Por qué es interesante para el proyecto?

ExpressJS es fundamental en un proyecto MERN porque actúa como el intermediario eficiente entre MongoDB y React, facilitando el flujo de datos mediante APIs RESTful. Su integración natural con Node.js y herramientas como Mongoose permite manejar datos en formato JSON de manera sencilla, optimizando la comunicación entre las capas del stack. Además, su flexibilidad, manejo de rutas, middleware personalizable y soporte para autenticación (como JWT) lo hacen ideal para desarrollar backends escalables y modulares. Todo esto contribuye a que el desarrollo full-stack sea más eficiente, aprovechando un único lenguaje: JavaScript.

## Fuentes

- [¿Qué es Express.js? Todo lo que Debes Saber](https://kinsta.com/es/base-de-conocimiento/que-es-express)
- [Introducción a Express/Node - Aprende desarrollo web | MDN](https://developer.mozilla.org/es/docs/Learn/Server-side/Express_Nodejs/Introduction)
- [Direccionamiento de Express](https://expressjs.com/es/guide/routing.html)
- [Express JS Ventajas y Desventajas: Todo lo que Necesitas Saber - Elemensoft](https://elemensoft.com/ventajas-desventajas-nodejs-express-desarrollo-web)
- [Diferencia entre ExpressJS y NodeJS: ¿cuál es la mejor opción?](https://www.weblineindia.com/es/blog/expressjs-vs-nodejs.html)
- [Desarrollo web con Express.js: Simplifica tus proyectos](https://apuntes.de/nodejs-desarrollo-web/expressjs)

# JSDoc

## Qué es JSDoc

JSDoc es una herramienta que permite generar documentación automática a partir de comentarios en el código fuente de JavaScript. Al usar anotaciones estructuradas en los comentarios, se puede crear documentación clara y detallada sobre las funciones, métodos y clases del código.

## Cómo funciona

1. **Comentarios especiales**:
   - Se agregan comentarios con una sintaxis específica en el código.
   - Estos comentarios incluyen etiquetas para describir parámetros, tipos de retorno y otra información relevante.

2. **Generación de documentación**:
   - JSDoc analiza los comentarios y genera documentación en formatos accesibles, como HTML, de manera automática.

## Ventajas de usar JSDoc

### Mejora de la comprensión del código
Proporciona descripciones detalladas que facilitan entender el funcionamiento y propósito de las distintas partes del código.

### Facilita el mantenimiento
Al contar con documentación precisa, el código puede mantenerse y actualizarse más fácilmente.

### Detección temprana de errores
La especificación de tipos y parámetros en los comentarios ayuda a identificar inconsistencias durante el desarrollo.

### Generación automática de documentación
Permite ahorrar tiempo y esfuerzo al crear documentación en diversos formatos de manera automática.

## Por qué es interesante añadir JSDoc en un proyecto

1. **Promueve buenas prácticas**:
   - Fomenta la escritura de código bien documentado, esencial para la colaboración y escalabilidad.

2. **Mejora la calidad del código**:
   - Ayuda a mantener un código limpio y comprensible, facilitando la implementación de nuevas funcionalidades.

3. **Facilita la incorporación de nuevos desarrolladores**:
   - Con una documentación clara, los nuevos miembros del equipo pueden entender rápidamente el proyecto.

4. **Integración con herramientas de desarrollo**:
   - Los entornos de desarrollo integrados (IDEs) reconocen las anotaciones de JSDoc, ofreciendo autocompletado y validación de tipos.

## Recursos adicionales

- **Aprender más sobre JSDoc**: [Documentación oficial de JSDoc](https://jsdoc.app/)
- **Tutorial en video**: [Consejo: Aprende a Documentar tu Código Javascript | JSDoc](https://www.youtube.com/watch?v=r0H-acWQS6c)

