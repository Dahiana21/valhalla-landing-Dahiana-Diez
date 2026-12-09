Promopt numero 1
Necesito crear la sesion testimonios donde tendra un titulo que dice Lo que dicen nuestros clientes y tiene 3 clientes diferentes donde cada uno tiene su nombre, rol y su comentario, esta sesion debe de tener dos flechas anterior y siguiente donde las referencias deben ser testimonial-1, testimonial-2 y testimonial-3 con estilo circular cada uno hace referencia a cada testimonio.
Respuesta:
Dahiana, pega este bloque después de la sección de preguntas y antes de </main>. La idea es mostrar un testimonio a la vez, con dos flechas circulares. Como todavía no me diste los nombres, roles y comentarios oficiales, usé tres ejemplos que puedes reemplazar.
<section class="testimonials" id="testimonials">
  <h2>Lo que dicen nuestros clientes</h2>

  <div class="testimonial-track">
    <!-- Cliente 1 -->
    <article class="testimonial-card" id="testimonial-1">
      <h3>Laura Gómez</h3>
      <p class="testimonial-role">Gerente de producto</p>

      <blockquote>
        El reporte nos ayudó a entender qué problemas debíamos corregir primero.
      </blockquote>

      <nav class="testimonial-arrows" aria-label="Controles del testimonio de Laura">
        <a href="#testimonial-3" aria-label="Testimonio anterior: Sofía">←</a>
        <a href="#testimonial-2" aria-label="Testimonio siguiente: Andrés">→</a>
      </nav>
    </article>

    <!-- Cliente 2 -->
    <article class="testimonial-card" id="testimonial-2">
      <h3>Andrés Pérez</h3>
      <p class="testimonial-role">Líder de desarrollo</p>

      <blockquote>
        Detectamos errores antes del lanzamiento y el equipo pudo corregirlos a tiempo.
      </blockquote>

      <nav class="testimonial-arrows" aria-label="Controles del testimonio de Andrés">
        <a href="#testimonial-1" aria-label="Testimonio anterior: Laura">←</a>
        <a href="#testimonial-3" aria-label="Testimonio siguiente: Sofía">→</a>
      </nav>
    </article>

    <!-- Cliente 3 -->
    <article class="testimonial-card" id="testimonial-3">
      <h3>Sofía Ramírez</h3>
      <p class="testimonial-role">Fundadora de una tienda en línea</p>

      <blockquote>
        Las recomendaciones fueron claras y pude explicarle al equipo qué cambios necesitábamos.
      </blockquote>

      <nav class="testimonial-arrows" aria-label="Controles del testimonio de Sofía">
        <a href="#testimonial-2" aria-label="Testimonio anterior: Andrés">←</a>
        <a href="#testimonial-1" aria-label="Testimonio siguiente: Laura">→</a>
      </nav>
    </article>
  </div>
</section>

Al pulsar →, el navegador busca el elemento con id="testimonial-2". Ese identificador está en la tarjeta de Andrés, así que el carrusel se desplaza hasta ella. El # se escribe en el href; el id lleva solo el nombre.
Si estás viendo a…	La flecha ← te lleva a…	La flecha → te lleva a…
Laura · testimonial-1	Sofía · testimonial-3	Andrés · testimonial-2
Andrés · testimonial-2	Laura · testimonial-1	Sofía · testimonial-3
Sofía · testimonial-3	Andrés · testimonial-2	Laura · testimonial-1


¿Por qué hay dos flechas en cada <article>? Porque sus destinos cambian según el cliente que estás leyendo. Como cada tarjeta ocupa el 100 % del ancho del carrusel, ves el par de flechas correspondiente a esa tarjeta. Para comprobarlo, pulsa tres veces la flecha derecha: debes recorrer Laura → Andrés → Sofía → Laura.

Use preguntas para que me generara valores del css exactos de cuanto espacio, margen debia tener cada sesion o cada elemento de mi html.


PROMPT PARA GENERAR EL README
hola necesito hacer un readme que contenga lo siguiente 
Título del proyecto, nombre completo, clan y cohorte.
o Enlaces al repositorio y al sitio publicado.
o Capturas en móvil (375 px) y escritorio (1440 px), y captura del validador W3C.
o Decisiones técnicas: 3 decisiones explicadas con tus palabras (por qué esa etiqueta,
por qué Grid o Flexbox en esa sección, cómo resolviste el menú sin JavaScript…).
o Plus realizados y, si hiciste el Plus A, qué framework elegiste y por qué.
o Declaración de uso de IA (sí/no, en qué y dónde está documentado).
o Retos encontrados y cómo los resolviste hazme preguntas que te ayuden a organizarlo bien

Aqui le dije cada aspecto para que el lo redactara de una mejor forma y de forma mas rapida ya que estaba sobre el tiempo.