---
name: reto-anuncios-estaticos
description: "Tanda de anuncios estáticos (imágenes) para Meta con el método del Reto de 0 a 5 Millones: primero se estudia la competencia y la voz del cliente, después se define el mensaje y los dolores con el alumno, después se planean de 10 a 30 anuncios en formatos realmente distintos, y recién ahí Codex genera las imágenes (con el plan de ChatGPT del alumno) y Claude las revisa una por una. Usar cuando el alumno diga 'hazme anuncios', 'anuncios de imagen', 'creativos para Meta', 'una tanda de anuncios', 'anuncios estáticos', '/reto-anuncios-estaticos', o cuando /reto-2-creativos llegue a las imágenes de anuncio y el alumno tenga Codex instalado."
---

# Reto · Anuncios estáticos que venden

Un anuncio no es una foto bonita del producto con el precio. Es una imagen
que hace que alguien se reconozca en un problema y quiera saber más. Por
eso este paso tiene 4 fases y **no se salta ninguna**: primero estudiar y
definir el mensaje, después producir.

Tú (Claude) diriges: investigas, propones, escribes los prompts y
revisas. **Codex solo dibuja.** El alumno decide el mensaje y aprueba.

## Reglas de plata

1. **Nada se genera antes de que el alumno apruebe el mensaje y el plan.**
   Cambiar una frase en el chat es gratis; después cuesta una imagen.
2. **Honestidad:** nunca inventar testimonios, reseñas, estudios, cifras ni
   sellos. Un testimonio solo va si es de un comprador real.
3. **Apify gasta créditos y Codex gasta del plan de ChatGPT.** Antes de
   cada corrida di cuánto es y espera el "dale".
4. **Revisar TODO antes de mostrar**, una imagen a la vez (fase 4).
5. Hablar simple, sin jerga. La primera vez que uses un término,
   explícalo en una frase. **Háblale siempre de tú** ("tienes", "escribe", "mira"), nunca de vos.

## Antes de empezar

- Lee `~/reto-0-a-5m/reto-{slug}.md`: producto, país, precio, CPA máximo y
  la página. Si no hay página todavía, primero `/reto-1-producto`.
- Codex instalado y con sesión (misma verificación del punto 0 de
  `/reto-pagina-codex`). Si el alumno no tiene Codex, mándalo a
  `/reto-2-creativos`, que hace 5 imágenes con Oktopus.
- Foto real y limpia del producto (`okto_product_images_get`): es la
  referencia para que el envase salga igual al real.
- Carpeta de trabajo: `~/reto-0-a-5m/{slug}/anuncios/` con `ref/`, `img/`
  y `final/`.

## Fase 1 · Estudiar

1. **La competencia en la Biblioteca de Anuncios** (Apify, igual que en
   `/reto-buscar-producto`; si el radar ya se corrió, reúsa esos datos).
   Busca el producto y su categoría y mira: cuántos anuncios hay, cuántos
   son imagen y cuántos video, a dónde mandan (WhatsApp o página), cuáles
   llevan más tiempo activos (esos venden) y qué tienen todos en común.
   **La oportunidad suele ser verse distinto:** si todos son rojos y
   gritones, el nuestro limpio y natural.
2. **La voz del cliente:** comentarios reales en videos sobre el PROBLEMA
   (no sobre el producto), en TikTok o Instagram. En Apify busca un actor
   de comentarios de TikTok y lee su esquema antes de correrlo. Anota
   frases textuales. El dolor más repetido casi nunca es el obvio.
3. **Marcas grandes** que venden algo parecido: qué formatos repiten.

Entrega un resumen corto en el chat (no un documento): cómo anuncia la
competencia, 5 a 10 frases reales de clientes y el hallazgo principal.

## Fase 2 · Definir el mensaje (conversando con el alumno)

Propón y deja que el alumno lo reescriba con sus palabras:

- **Mensaje de fondo**, en una frase, como lo diría el cliente.
- **Los 5 dolores profundos:** emociones, no situaciones. Miedo, pena,
  frustración, lo que piensa la pareja, no entender qué pasa. Las
  situaciones (el calor, el gimnasio, el trabajo) son el escenario del
  anuncio, no el ángulo.
- **El mecanismo** (por qué pasa de verdad) y **el villano** (lo que la
  gente hace hoy y no le funciona). Fórmula: "No es X, es Y".
- **El cierre fijo del texto:** "Si quieres [resultado], [producto] es tu
  mejor opción. Te lo enviamos y pagas solo cuando lo recibes en tu casa."
  Antes del cierre van el precio y el envío.

Nombra lo que la persona SIENTE, no el nombre técnico: "¿Te pesan las
piernas al final del día?" le gana a "piernas cansadas".

## Fase 3 · Planear la tanda

Pregunta: *"¿Tanda corta de 10 o completa de 20 a 30?"* Con poco
presupuesto, 10 bien distintos alcanzan para la primera prueba.

Arma la lista en el chat, agrupada por dolor, una línea por anuncio:
código · formato · texto exacto de la imagen · etapa (N1 descubrir, N2
creer, N3 decidir). Reglas:

- **Un solo ángulo por anuncio.**
- **Formatos realmente distintos.** Meta trata los parecidos como uno
  solo: cambiar el color o el titular no cuenta; cambiar la escena, el
  formato o la razón de compra sí. Catálogo en `references/formatos.md`.
- Ganchos y estructuras probadas en `references/ganchos-y-textos.md`.
- Muestra el problema de varias maneras para comparar (foto, dibujo, sobre
  un objeto).
- **Dentro de la imagen NO van el precio, el envío ni "pagas al
  recibir":** eso va en el texto del anuncio y en la página.

Lee `references/reglas-meta.md` y avísale UNA vez al alumno qué anuncios
de la lista tienen más riesgo de rechazo. Él decide.

**Espera su OK a la lista completa.**

## Fase 4 · Producir, revisar y corregir

1. **El sello** (opcional, muy útil cuando el producto resuelve un
   problema que se ve): un círculo con una foto realista del problema,
   borde rojo, y una flecha roja hacia el producto. Quien ve el anuncio
   entiende en un segundo de qué se habla. Genéralo primero con Codex como
   imagen aparte (cuadrada, fondo blanco) y úsalo como segunda referencia.
2. **Generar con Codex**, una imagen por llamado, en 4:5:
   ```bash
   printf '%s' "Usa tu herramienta de generación de imágenes para crear UNA sola imagen vertical en proporción 4:5 exacta (1080×1350 píxeles).
   Instrucciones de la imagen:
   <PROMPT DE ESTE ANUNCIO>
   Guarda la imagen como <CARPETA>/img/A01.png y responde solo con la ruta. No hagas nada más." \
   | <ruta-de-codex> exec --skip-git-repo-check -C "<CARPETA>" -s workspace-write \
     -c 'approval_policy="never"' -i "<CARPETA>/ref/producto.jpg" -
   ```
   - De a 3 a la vez como máximo. Cerca de un minuto por imagen.
   - Prompt en inglés; todo texto visible en español EXACTO y entre
     comillas. Pocas palabras, letra grande.
   - El producto "idéntico a la referencia" y de su tamaño real.
   - Sin logos de otras marcas (Google, WhatsApp, Instagram, Apple): los
     chats, buscadores y notas son genéricos.
3. **Revisar una por una** (abre cada archivo):
   - Ortografía letra por letra: ñ, tildes, signos de apertura. "Año" sin
     ñ es otra palabra.
   - Texto tapado o cortado, manos o cuerpos deformes, elementos raros.
   - Que se entienda el problema: si "no se entiende", le falta el sello
     o la imagen del problema.
   - Nada que rompa la regla 2.
4. **Para corregir, regenerar desde cero** con el prompt ajustado. Editar
   una imagen ya hecha casi siempre daña los textos.
5. **Mostrárselas al alumno una por una**, numeradas (abre la carpeta
   `final/` para que las pase), no en una cuadrícula chiquita. Que diga
   sí, no o cambiar.
6. **Entregar:** `final/` con las aprobadas (`01_A01.png`…) y `textos.md`
   con el texto de cada anuncio: 1 a 3 líneas que siguen la idea de la
   imagen + precio y envío + el cierre fijo.

## Cómo pasan a la campaña

`/reto-3-campana` sube cada imagen a la biblioteca de la cuenta
publicitaria y la amarra con su `image_hash`. Como estas imágenes están en
el computador del alumno:

- Si el conector de Meta tiene subida de imagen local
  (`ads_creative_upload_local_image`), usa esa.
- Si no, saca una dirección pública subiéndola a Oktopus:
  `okto_landing_media_upload` con el `landing_id` de la página y `kind:
  "image"`, un `curl` por imagen, y esa `url` va a
  `ads_creative_upload_media`.

Con poco presupuesto se lanzan de a 5: los 5 dolores distintos primero.
El resto queda para TEST#2 y para ir metiendo 2 o 3 conceptos nuevos por
semana. Un anuncio que vende se deja correr; no se apaga por aburrimiento.

## Cierre

Actualiza el ledger (cuántos anuncios, dónde quedaron) y cierra con:

> **Tu tanda quedó en `~/reto-0-a-5m/{slug}/anuncios/final/` con sus
> textos. Para subir la campaña, escribe `/reto-3-campana`.**

## Archivos de esta skill

- `references/formatos.md` · catálogo de formatos con etapa y ejemplo.
- `references/ganchos-y-textos.md` · ganchos, estructuras y el texto.
- `references/reglas-meta.md` · qué rechaza Meta y cómo decirlo.
- `references/caso-ejemplo.md` · un caso real: del primer intento fallido
  a la tanda aprobada, con cada corrección.
