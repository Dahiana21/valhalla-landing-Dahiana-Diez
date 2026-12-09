# Valhalla
## Información General
- **Proyecto:** Valhalla
- **Autora:** Dahiana Diez Toro
- **Clan:** Tesla
- **Cohorte:** 8

## Enlaces del proyecto
- **Repositorio:** https://github.com/Dahiana21/valhalla-landing-Dahiana-Diez.git
- **Sitio publicado:**  https://dahiana21.github.io/valhalla-landing-Dahiana-Diez/

## Capturas de pantalla
### Móvil (375 px)
![Captura móvil 1 (375 px)](assets/capturas/img375_1.png)
![Captura móvil 2 (375 px)](assets/capturas/img375_2.png)

### Escritorio (1440 px)
![Captura escritorio 1 (1440 px)](assets/capturas/img1440_1.png)
![Captura escritorio 2 (1440 px)](assets/capturas/img1440_2.png)

### Validador W3C
![Captura del validador W3C](assets/capturas/w3c.png)

## Decisiones técnicas
1. **Etiquetas HTML semánticas e interactividad nativa:** Estructuré la página con `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<blockquote>` y `<footer>` para dar jerarquía clara al contenido. Para las preguntas frecuentes utilicé `<details>` y `<summary>` y para los formularios `<fieldset>`, `<legend>` y `<label>`, logrando acordeones desplegables y validación básica sin depender de JavaScript.
2. **Combinación de Flexbox y CSS Grid según el componente:** Empleé Flexbox en `.header` y `.navbar` para alinear elementos y permitir `flex-wrap: wrap` en pantallas pequeñas, además de usar `display: flex` con `overflow-x: auto` y `scroll-snap-type: x mandatory` en `.testimonial-list` para el desplazamiento horizontal en móvil y tablet. En secciones de bloques y columnas como `.about`, `.services-content` y `.faq` (y en `.testimonial-list` a partir de `1024px`) usé CSS Grid (`grid-template-columns`) para controlar mejor las filas, columnas y espacios (`gap`).
3. **Navegación y resaltado sin JavaScript:** Resolví la navegación interna con enlaces ancla (`#about`, `#services`, `#faq`, `#testimonials`, `#precios`) y el selector `:target` en `.testimonial-list article:target` junto con los botones numerados de `.testimonial-circle` para enfocar y resaltar un testimonio específico sin escribir código JavaScript.

## Declaración de uso de IA
- **¿Se usó IA?:** Sí.
- **En qué se usó:** Apoyo para definir medidas específicas en CSS y asistencia en el diseño/estructura de las tarjetas de testimonios, tambien para generar el README.
- **Dónde está documentado:** En esta misma sección del `README.md` y en PROMPTS.md 

## Retos encontrados
- **Estructura del CSS y coordinación de componentes:** El mayor reto fue organizar la estructura general del CSS y hacer que todos los componentes (`header`, `hero`, `about`, `services`, `faq`, `testimonials` y `footer`) encajaran de forma coherente y responsiva.
- **Cómo se resolvió:** Dividiendo los estilos por secciones, centralizando colores y tipografía en variables CSS (`:root`), aplicando enfoque móvil con *media queries* progresivas (`768px` y `1024px`) y ajustando el comportamiento de cada bloque hasta lograr un diseño visualmente consistente.