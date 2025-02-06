# Principios fundamentales y pautas asociadas
## Perceptible
Toda la información debe ser accesible para todos los sentidos.

Pautas asociadas:

- Proporcionar alternativas textuales para contenido no textual
- Crear contenido adaptable a diferentes presentaciones
- Distinguir el contenido del fondo
- Hacer el contenido perceptible a través de diferentes sentidos

### Ejemplo práctico: Proporcionar texto alternativo para imágenes. Por ejemplo:

```xml
<img src="logo.png" alt="Logo de la empresa XYZ">
```

## Operable
Implica que todos los usuarios puedan navegar y usar tu sitio web, sin importar cómo interactúen con él.

Pautas asociadas:

- Hacer todas las funcionalidades accesibles desde el teclado
- Dar tiempo suficiente para leer y usar el contenido
- Evitar contenido que pueda causar convulsiones
- Proporcionar medios para ayudar a los usuarios a navegar y encontrar contenido

### Ejemplo práctico: Asegurar que todos los elementos interactivos sean accesibles mediante teclado:

```js
document.getElementById('miBoton').addEventListener('keydown', function(event) {
  if (event.key === 'Enter') {
    // Acción del botón
  }
});
```

## Comprensible
El contenido y la funcionalidad de la web deben ser fáciles de entender para todos.

Pautas asociadas:

- Hacer el contenido legible y comprensible
- Hacer que las páginas web aparezcan y operen de manera predecible
- Ayudar a los usuarios a evitar y corregir errores

### Ejemplo práctico: Proporcionar instrucciones claras para los formularios:

```xml
<label for="telefono">Número de teléfono (formato: 123-456-7890):</label>
<input type="tel" id="telefono" pattern="[0-9]{3}-[0-9]{3}-[0-9]{4}" required>
```

## Robusto
Debe funcionar correctamente en diferentes navegadores, dispositivos y con tecnologías de asistencia.

Pautas asociadas:

Maximizar la compatibilidad con las aplicaciones de usuario actuales y futuras

### Ejemplo práctico: Usar HTML semántico para mejorar la compatibilidad:
```xml
<nav>
  <ul>
    <li><a href="#inicio">Inicio</a></li>
    <li><a href="#servicios">Servicios</a></li>
    <li><a href="#contacto">Contacto</a></li>
  </ul>
</nav>
```

## NIVELES DE CONFORMIDAD

Las WCAG 2.1 establecen tres niveles de conformidad: 

- **Nivel A**: Nivel mínimo de accesibilidad. Cumple con los criterios básicos.
- **Nivel AA**: Nivel objetivo recomendado. Aborda una gama más amplia de barreras de accesibilidad y es el estándar comúnmente adoptado.
- **Nivel AAA**: Nivel más alto de accesibilidad. Puede ser difícil de implementar en todos los tipos de contenido.

El objetivo es alcanzar el nivel AA de conformidad, que proporciona un equilibrio entre accesibilidad y practicidad de implementación.
Para alcanzar dicho nivel, un sitio web debe cumplir con todos los criterios de los niveles A y AA. Esto incluye aspectos como:

- Proporcionar subtítulos para contenido de audio en directo
- Asegurar un contraste de color suficiente
- Permitir el cambio de tamaño del texto sin pérdida de funcionalidad
- Usar encabezados y etiquetas descriptivos
- Identificar el idioma de las partes del contenido que difieran del idioma principal de la página.
- Mantener una navegación coherente en todo el sitio web.
- Proporcionar mensajes de error claros y descriptivos en los formularios, con sugerencias para corregirlos.
- Implementar mecanismos para prevenir errores en transacciones importantes, como confirmaciones o opciones para revertir acciones.
- Garantizar que el contenido se ajuste al tamaño de la pantalla sin necesidad de desplazamiento horizontal (diseño responsivo).
- Asegurar un contraste suficiente para elementos gráficos y bordes de componentes de interfaz.
- Permitir personalizar el espaciado del texto para mejorar la legibilidad.
- Usar texto en lugar de imágenes de texto cuando sea posible.

