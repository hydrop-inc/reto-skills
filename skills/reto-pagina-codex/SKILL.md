---
name: reto-pagina-codex
description: "Página de venta del Reto de 0 a 5 Millones (Persuasiva o Solo imágenes), armada desde Claude con las imágenes generadas por Codex: Claude escribe los textos y los prompts, le pide cada imagen a Codex (con el plan de ChatGPT del alumno, sin gastar las imágenes de Oktopus), las revisa, las sube por el MCP de Oktopus y deja la página Premium Persuasiva lista para publicar. Usar cuando el alumno diga 'hazme la página con Codex', 'página persuasiva', 'página premium', 'página solo de imágenes', 'que Codex haga las imágenes', '/reto-pagina-codex', o cuando /reto-1-producto llegue al paso de la página y el alumno tenga Codex instalado."
---

# Reto · Página Persuasiva con imágenes de Codex

Tú (Claude) diriges todo: textos, plan de imágenes, revisión y subida.
**Codex solo dibuja.** Oktopus arma la página con su checkout contra
entrega, los combos y el pixel. No se escribe HTML y no se gastan las
imágenes IA del plan de Oktopus: solo un cupo de página.

## Reglas de plata

1. **El pixel va ANTES de publicar** (igual que en `/reto-1-producto`).
2. **El precio sale de la fórmula**, nunca del azar: el de
   `/reto-1-producto` o `okto_price_recommend`.
3. **Nada se publica sin el OK del alumno**, y nada en la primera pasada:
   primero ve las imágenes y los textos.
4. **Honestidad:** nada de reseñas, estudios, sellos, plazos ni escasez
   inventados, ni en los textos ni DENTRO de las imágenes. Oktopus rechaza
   la página si los encuentra.
5. Cada imagen gasta del plan de ChatGPT del alumno. Dile cuántas son
   antes de arrancar.
6. **Háblale siempre de tú** ("tienes", "escribe", "mira"), nunca de vos.

## 0. Lo que tiene que estar listo

**Oktopus:** `okto_account_status` responde. Si no, `/reto-0-requisitos`.
La llave necesita permiso de páginas (`landings:write`).

**Codex** (el agente de OpenAI; usa la cuenta de ChatGPT del alumno).
Búscalo en este orden y quédate con el primero que exista:

```bash
which codex
ls /Applications/Codex.app/Contents/Resources/codex /Applications/ChatGPT.app/Contents/Resources/codex ~/.codex/plugins/.plugin-appserver/codex 2>/dev/null
```

Después verifica la sesión: `<ruta-de-codex> login status` debe decir que
está conectado con ChatGPT.

Si no está instalado, guía al alumno (no lo hagas sin avisarle):
1. `npm install -g @openai/codex` (necesita Node), o instalar la app de
   Codex desde chatgpt.com/codex.
2. `codex login` → se abre el navegador → entra con su cuenta de ChatGPT.
3. Volver a correr la verificación de arriba.

Si el alumno no tiene Codex ni quiere instalarlo, no inventes imágenes:
mándalo a `/reto-1-producto`, que usa las imágenes de Oktopus.

**Prueba de un minuto antes de seguir:** genera UNA imagen cualquiera con
la receta del punto 4 y confirma que el archivo existe. Si falla acá, se
arregla acá, no con 15 imágenes en cola.

## Dos tipos de página (preguntar cuál)

- **Persuasiva** (puntos 1 a 7 de abajo): la más completa. Textos de
  Oktopus + carrusel de 10 imágenes, comparador, sellos y preguntas.
- **Solo imágenes** (ver "Variante" al final): la página ES una tira de 6
  a 10 imágenes con el texto escrito adentro. Oktopus pone el precio, los
  combos y los botones de compra. Es la más rápida de armar.

Si el alumno no sabe, recomienda Persuasiva para un producto que necesita
explicación, y Solo imágenes para uno que se entiende con verlo.

## 1. El molde manda

Llama `okto_premium_playbook` y lee completa la sección `persuasiva`:
campos, límites de caracteres, qué se rechaza y el ejemplo de llamada.
**Si el molde contradice esta skill, gana el molde.** Si responde que la
plantilla no está disponible para la cuenta, dilo tal cual y ofrece
`/reto-1-producto`.

## 2. Antes de escribir

1. **Producto y precio.** `okto_product_lookup` → `product_id`. Si el
   producto todavía no está en Oktopus, primero los puntos 1 a 3 de
   `/reto-1-producto` (precio, pixel, importar de Dropi). Confirma con el
   alumno precio y combos (1 unidad y 2 unidades es el arranque normal).
2. **Fotos reales del producto.** `okto_product_images_get` → descárgalas
   a la carpeta de trabajo. Son la REFERENCIA de forma, color, etiqueta y
   tamaño. No se publican tal cual.
3. **El mensaje.** Si viene de `/reto-buscar-producto`, usa los ángulos
   de los anuncios que encontró el radar. Define con el alumno: 3 a 5
   dolores reales, por qué pasa (el mecanismo) y qué hace mal la gente
   hoy (el villano).

## 3. Textos y plan de imágenes (se aprueban ANTES de generar)

Escribe los textos respetando los límites del molde. Español neutro, de
tú, directo:
- **Promesa:** el resultado concreto con los dolores por su nombre.
- **Subtítulo:** quita la culpa y explica en una frase por qué pasa.
- **"¿Te pasa esto?":** situaciones concretas, las que dan pena decir.
- **Preguntas frecuentes (máx. 8):** primero las objeciones reales.
- **Cierre:** "Si quieres [resultado], [producto] es tu mejor opción."
- "Envío sin costo", nunca "envío gratis".

**El carrusel es un embudo de 10 imágenes, en este orden:**
1. Lo que hace el producto, de un vistazo (4 dolores → 4 beneficios).
2. El problema principal: antes y después.
3. Un dolor con emoción: una persona reaccionando.
4. Otro dolor.
5. El mecanismo: por qué pasa.
6. Cómo actúa el producto, en 3 pasos.
7. El villano: lo que no funciona, frente al producto.
8. La oferta: alguien recibe una caja en la puerta y paga al recibir.
9. Prueba de uso, sin caras.
10. La caja al abrirla.

Más lo que pida el molde: fotos de uso (3 a 5, de celular, casa real,
SIN caras, producto de su tamaño real), la historia y el comparador
antes/después (el "después" se describe igual al "antes": mismo encuadre,
misma luz, solo sin el problema).

Muéstrale al alumno una tabla: número, para qué sirve cada imagen y el
texto exacto que llevará escrito. **Espera su OK.** Cambiar un texto acá
es gratis; después cuesta una imagen.

## 4. Generar con Codex (la receta)

Carpeta de trabajo: `~/reto-0-a-5m/{slug}/pagina/` con `ref/` (fotos del
producto) e `img/` (resultados).

Una imagen = un llamado. El prompt va por la entrada estándar:

```bash
printf '%s' "Usa tu herramienta de generación de imágenes para crear UNA sola imagen vertical en proporción 3:4.
Instrucciones de la imagen:
<PROMPT DE ESTA IMAGEN>
Guarda la imagen como <CARPETA>/img/01.png y responde solo con la ruta. No hagas nada más." \
| <ruta-de-codex> exec --skip-git-repo-check -C "<CARPETA>" -s workspace-write \
  -c 'approval_policy="never"' -i "<CARPETA>/ref/producto.jpg" -
```

- `-i` pasa la foto real del producto como referencia. Úsala en TODA
  imagen donde aparezca el producto; sin ella Codex inventa el envase.
- Tarda cerca de un minuto por imagen y sale en 3:4 (1086×1448), que es
  lo que Oktopus acepta. No recortes ni cambies la proporción.
- Corre de a **3 a la vez** como máximo (en segundo plano) y avísale al
  alumno: *"son N imágenes, van saliendo de a tres, no cierres la
  ventana"*.
- Si un archivo no aparece, reintenta esa imagen UNA vez. Si vuelve a
  fallar, muestra el error de Codex tal cual.

**Cómo escribir cada prompt:**
- Describe la escena en inglés; todo texto visible en español EXACTO y
  entre comillas ("Pagas al recibir"). Pocas palabras por imagen.
- El producto "idéntico a la imagen de referencia: misma forma, color y
  etiqueta", y de su tamaño real en la mano o en la mesa.
- Sin logos ajenos, sin marcas de agua, sin precios, sin estrellas ni
  número de reseñas, sin sellos de certificación.
- Personas de la región del alumno; en fotos de uso, sin caras.

## 5. Revisar cada imagen (no se sube nada sin mirarla)

Abre cada archivo y revisa, una por una:
- **Ortografía del texto**, letra por letra: ñ, tildes, signos de
  apertura. Un texto mal escrito = se regenera, no se edita.
- El producto se parece a la referencia y tiene tamaño creíble.
- Manos y cuerpos sin deformaciones. Sin caras donde no van.
- No promete nada que la regla 4 prohíba.

Las que fallen se regeneran desde cero con el prompt corregido. Muéstrale
al alumno el conjunto final y pide su OK antes de subir.

## 6. Subir y crear la página

1. `okto_premium_image_upload` → `upload_url`. Una subida por imagen:
   ```bash
   curl -sS -X POST --data-binary @img/01.png -H "Content-Type: image/png" "<UPLOAD_URL>"
   ```
   Guarda la `url` que responde cada una. Si dice `wrong_ratio`, esa
   imagen no salió en 3:4: regenérala.
2. `okto_landing_create_premium` con `template: "premium-persuasiva"`,
   el `product_id`, los textos, las imágenes y los combos, tal como lo
   pide el molde. Si responde `ok:false`, lee `problems[]`, corrige
   exactamente eso y vuelve a llamar. Para corregir una página ya creada:
   la misma llamada con `replace_landing_id`.
3. Queda en **borrador**. Pásale al alumno el enlace para verla.

## 7. Publicar y verificar

Con el OK del alumno y el pixel ya instalado (`okto_pixel_get`):
`okto_landing_publish`, y espera a que `okto_landing_get` diga que está
en vivo. Después:
1. Trae el HTML de la dirección pública y confirma que el **precio** es el
   correcto y que el **ID del pixel** aparece. Si no, republicar.
2. Que el alumno la abra en su celular: la promesa se lee primero, el
   carrusel cuenta la historia en orden y el botón abre el formulario.

Los pedidos de una página publicada son reales: para probar, haz uno y
cancélalo con `okto_order_update_status`.

## Variante: página "Solo imágenes"

Mismas reglas de plata, mismo punto 0, misma receta de Codex (punto 4) y
misma revisión (punto 5). Cambia esto:

1. **La guía:** llama `okto_page_playbook` y lee `pagina_solo_imagenes`.
   Manda sobre esta skill. Si dice `acceso.disponible: false`, dilo tal
   cual y ofrece la Persuasiva.
2. **El plan (6 a 10 imágenes, se aprueba antes de generar):**
   1. La promesa con el producto ("Pagas al recibir" abajo).
   2. El problema, sin el producto.
   3. Antes y después.
   4. Cómo se usa, en 3 pasos.
   5. Para qué sirve o qué incluye.
   6. Recíbelo en casa y paga al recibir.

   Todo el texto va DENTRO de la imagen: pocas palabras, letra grande, que
   se lea en un celular. Sin precios en las imágenes: el precio lo pone
   Oktopus debajo de la imagen 1, y así se puede cambiar sin rehacer nada.
3. **Subir:** `okto_image_page_image_upload` → `upload_url`; una subida
   por imagen con el mismo `curl` del punto 6. Guarda la `url` de cada
   respuesta.
4. **Crear:** `okto_landing_create_image_page` con el `product_id`, las
   `images` en orden (cada una con su `alt`: qué muestra y qué texto trae),
   los `packs`, y 1 o 2 `buttons` (por ejemplo después de la imagen 3 y de
   la última). Queda en borrador.
5. **Publicar y verificar:** igual que el punto 7.

Esta página usa el formulario de pedido de siempre. El formulario nuevo de
alta conversión hoy solo lo tienen las páginas HTML propias.

## Cierre

Actualiza `~/reto-0-a-5m/reto-{slug}.md` (precio, CPA máximo, página,
fecha) y cierra con:

> **Tu página de {producto} está en {URL}, con las imágenes que hizo
> Codex y tu pixel instalado. Cuando quieras armar los anuncios, escribe
> `/reto-2-creativos`.**
