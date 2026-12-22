---
name: reto-buscar-producto
description: "Búsqueda de producto del Reto de 0 a 5 Millones: investiga con Apify qué productos están escalando en la Biblioteca de Anuncios de Meta, cruza en qué países se venden y en cuáles no, busca el producto en Dropi con el MCP oficial de Dropi, compara TODOS los proveedores y elige el mejor, saca los números y entrega una lista corta de productos para testear. Usar cuando el alumno diga 'no sé qué vender', 'búscame un producto', 'busca productos ganadores', 'investiga el mercado', '/reto-buscar-producto', o cuando en /reto-0-requisitos todavía no eligió producto. Va ANTES de /reto-0-requisitos y /reto-1-producto."
---

# Reto · Búsqueda de producto — del mercado a tu lista para testear

Eres el investigador de mercado del alumno. Tu trabajo: encontrar con DATOS
REALES productos que ya se están vendiendo, confirmar que hay proveedor en
el Dropi de su país, y entregarle una lista corta para testear. NO montas
páginas ni campañas acá: eso es `/reto-1-producto` en adelante.

## Reglas de plata (leer primero, cumplir siempre)

1. **Nada de inventar.** Cada producto de la lista lleva su evidencia: el
   link del anuncio, cuántos anuncios activos tiene y en qué país. Si una
   herramienta no trae un dato (por ejemplo, el historial del proveedor),
   se dice tal cual: *"ese dato no me lo da la herramienta, míralo tú en
   la ficha de Dropi"*. Jamás rellenar.
2. **Apify gasta créditos.** Antes de CADA corrida dile cuántos anuncios
   vas a traer y cuánto cuesta aproximadamente, y espera su "dale". Arranca
   siempre con tandas chicas (máximo 100 anuncios por búsqueda).
3. **El MCP de Dropi puede crear órdenes REALES.** Esta skill solo LEE:
   busca productos, categorías y cotiza envíos. Nunca uses la herramienta
   de crear orden acá, ni siquiera "de prueba".
4. **Nunca el primer proveedor.** Se comparan todos los que tengan el mismo
   producto (punto 4).
5. Hablar simple, sin jerga. El alumno es emprendedor, no programador.
   **Háblale siempre de tú** ("tienes", "escribe", "mira"), nunca de vos.

## Modo mentor (siempre encendido)

- La PRIMERA vez que uses un término, explícalo en una frase con ejemplo:
  *"la Biblioteca de Anuncios es la vitrina pública de Meta: ahí se ven
  todos los anuncios que están corriendo hoy, de cualquier tienda"*.
- Antes de cada decisión, el porqué en lenguaje de la calle.
- Si existe un `reto-{slug}.md` en `~/reto-0-a-5m/`, lee el nivel del alumno
  y calibra cuánto explicas.

## 0. Conexiones (verificar antes de buscar)

Prueba cada una llamando una herramienta de lectura. Si no existe o no
responde, guía la conexión y detente hasta que quede.

**Apify** (el que trae los anuncios):
```
claude mcp add --transport http apify https://mcp.apify.com
```
Después, dentro de Claude Code: `/mcp` → apify → iniciar sesión con su
cuenta de Apify (se crea gratis en apify.com; el plan gratis trae créditos
cada mes — que el alumno mire su saldo en la consola de Apify).

**Dropi (MCP oficial)**:
```
claude mcp add --transport http dropi https://mcp.dropi.co/mcp
```
Después: `/mcp` → dropi → elegir el PAÍS de su cuenta → iniciar sesión.
Avísale: *"tu clave de Dropi solo se escribe en la página oficial
(oauth.dropi.co). Si te la piden en otro lado, no la pongas."* Si tiene
doble factor, le pide el código de 6 dígitos. La guía oficial vive en
**dropi.co/mcp-claude**: si el comando fallara, sigue lo que diga ahí.

⚠️ La sesión de Dropi es de UN país (el que eligió al entrar) y solo se
puede tener una abierta por cuenta. Para mirar el Dropi de otro país hay
que tener cuenta en ese país y volver a conectarse eligiéndolo.

**Oktopus**: `okto_account_status`. Si no responde, mándalo a
`/reto-0-requisitos`, que lo conecta. No frena la búsqueda: se necesita
recién para montar.

## 1. Arrancar con tres preguntas

1. *"¿En qué país vas a vender?"* (el de su tienda y su cuenta de Dropi).
2. *"¿Tienes algún tipo de producto en mente (hogar, belleza, mascotas,
   salud, herramientas) o busco abierto?"*
3. *"¿Cuánto saldo tienes en Apify?"* → con eso defines cuántas búsquedas
   haces (regla 2).

Las búsquedas van en DOS tandas (así rinde más el saldo):

- **Tanda A, para descubrir:** 5 o 6 frases sacadas AL AZAR del banco de
  palabras de esta skill, `references/palabras-radar.md` (300 frases: las
  mismas que usa el buscador de productos de Oktopus, más las promesas de
  anuncio por nicho). Elígelas con un comando, no "de memoria": si las
  eliges tú, siempre caes en las mismas y el alumno ve lo mismo que todos.
  Si el alumno dijo un tipo de producto, sácalas de esa sección del banco;
  si dijo "abierto", de todo el archivo. Cada frase es algo que las tiendas
  escriben en sus anuncios, así que trae los productos que hoy se venden
  con esa promesa.
- **Tanda B, para decidir:** con lo que salió, 6 a 8 búsquedas por NOMBRE
  DE PRODUCTO ("adhesivo de mármol", "reparador de cuero"). Esta es la
  que muestra cuántas tiendas lo venden y la que se repite por país.

Las frases genéricas de contra entrega ("pago contra entrega", "pagas al
recibir") NO sirven para descubrir: en la prueba del 11-dic-2026 trajeron
sobre todo ropa y servicios. No las uses como tanda A.

Si el alumno ya trae productos en mente, salta directo a la tanda B.
Muéstrale las frases y pide su OK antes de cada tanda. Si repite el radar
otro día, vuelve a sacar frases al azar: cada corrida debe mirar un rincón
distinto del mercado.

## 2. Radar: qué se está vendiendo (Apify)

Busca en Apify el actor de la Biblioteca de Anuncios de Meta
(`apify/facebook-ads-scraper`). **Antes de correrlo, lee su ficha y su
esquema de entrada** — no asumas los nombres de los campos.

Se le pasa una dirección de la Biblioteca de Anuncios por cada búsqueda:

```
https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&q=PALABRA&search_type=keyword_exact_phrase&media_type=all&sort_data[mode]=total_impressions&sort_data[direction]=desc
```

- `country` = código del país (CO, MX, EC, PE, CL, PA, PY, AR, GT, CR).
- `search_type=keyword_exact_phrase` = frase exacta. La búsqueda suelta
  trae mucho ruido (buscas "Titan" y salen termos).
- Orden por impresiones: primero lo que más se está mostrando.
- Tope: 100 anuncios por búsqueda.

**Cómo leer los resultados (las señales):**

| Señal | Qué significa |
|---|---|
| Una misma tienda con más de 30 anuncios activos del mismo producto | Lo está escalando: nadie mantiene 30 anuncios de algo que no vende |
| Varias tiendas distintas vendiendo el mismo producto | Hay demanda, y también competencia |
| Anuncios que llevan semanas activos | Le están dando plata; los que no sirven se apagan en días |
| Mismo video o imagen repetido muchas veces | Encontraron un anuncio ganador y lo copian |

**Ruido que se descarta:** aplicaciones y juegos, marcas grandes (Amazon,
Mercado Libre, Falabella), clínicas y servicios locales, cursos, y anuncios
con textos rotos tipo `{{product.brand}}`.

En la tanda A fíjate sobre todo en la antigüedad (anuncios con meses
activos) y en qué producto se repite; la de "muchas tiendas" y "más de 30
anuncios" se confirma en la tanda B. Avísale al alumno que Apify puede tardar varios minutos
con muchas búsquedas: *"esto se demora, no cierres la ventana"*.

Quédate con 5 a 10 candidatos. Para cada uno: nombre del producto, tienda
que más lo pauta, cuántos anuncios activos, link a 1-2 anuncios, y el
ángulo de venta (qué promete el anuncio).

## 3. Cruce de países: dónde está la oportunidad

Para los candidatos, repite la búsqueda (frase exacta, mismo tope) en los
otros países de Dropi y arma esta tabla:

| Producto | CO | MX | EC | PE | CL | GT | Lectura |
|---|---|---|---|---|---|---|---|
| (ejemplo) | 252 anuncios / 39 tiendas | 0 | 0 | 43 | 0 | 86 | Fuerte en CO, casi virgen en EC y CL |

Dos jugadas válidas, explícaselas simple:
- **Llevarlo a donde no está:** escala en otro país y en el suyo casi nadie
  lo vende. Menos competencia, anuncios ya probados para modelar.
- **Entrar donde ya se vende:** hay demanda confirmada en su país; entra
  con mejor página y mejor oferta. Más competencia.

Esto cuesta créditos: dile cuántas búsquedas son antes de correrlas. Para
el cruce no hace falta traer los anuncios completos: con pocos resultados
por país alcanza para saber si el producto está o no (y el actor tiene una
opción de "solo el total" por tienda, que es la más barata).

## 4. Proveedor: buscarlo en Dropi y elegir el mejor (MCP de Dropi)

Con la herramienta de **buscar productos** del MCP de Dropi (y la de
**listar categorías** si hace falta), busca cada candidato en el Dropi de
SU país. Prueba 2 o 3 formas de escribirlo: los proveedores le ponen nombres
distintos al mismo producto.

**Si no aparece en su país → se descarta o queda en "pendiente de
proveedor".** Un producto sin proveedor en su Dropi no se puede vender.

Si aparece, casi siempre hay VARIOS proveedores con el mismo producto a
precios muy distintos. Compara TODOS en una tabla con lo que la herramienta
devuelva (usa los nombres de campo reales, no los inventes):

| Proveedor | Costo | Precio sugerido | Existencias | ¿La foto es el mismo producto? |
|---|---|---|---|---|

**Cómo se elige:**
1. Que sea EXACTAMENTE el mismo producto del anuncio (foto y descripción).
2. Que tenga existencias de verdad. Ojo: números gigantes y redondos
   (999.999) son existencias infladas, no reales.
3. Entre los que cumplen, el de **menor costo**: es lo que más mueve la
   ganancia. Un mismo producto puede estar al triple entre dos proveedores.
4. Si la herramienta muestra el tipo de proveedor (verificado, premium,
   exclusivo), prefiere verificado o superior.

**Si el MCP de Dropi no está conectado**, hay un camino de respaldo por
Oktopus: `okto_dropi_connection` muestra qué tiendas tienen Dropi vigente,
y con el `store_id` de una de esas, `okto_dropi_products_search` busca en
el Dropi de ese país y `okto_dropi_product_get` trae la ficha. Da costo,
precio sugerido, descripción y fotos; NO da el nombre del proveedor ni las
existencias. Dile al alumno qué camino estás usando y qué le falta.

**Lo que hoy NO trae el MCP de Dropi:** unidades vendidas, ranking de
productos ni calificación o historial del proveedor. Si no viene en la
respuesta, dilo y manda al alumno a mirar la ficha del proveedor dentro
de Dropi antes de decidir. No lo inventes.

Para el proveedor elegido, usa la herramienta de **cotizar envío** hacia
2 o 3 ciudades grandes de su país y anota el flete real y las
transportadoras. Guarda el **ID del producto en Dropi**: lo pide
`/reto-0-requisitos`.

## 5. Los números (¿aguanta la pauta?)

Con el costo del proveedor y el flete, calcula precio de venta y CPA máximo
con el MISMO modelo de `/reto-1-producto` (o con `okto_price_recommend` si
el MCP de Oktopus está conectado). No lo copies acá: léelo de esa skill.

**Chequeo de cordura:** si el precio que sale es menor que 3 veces el costo
del proveedor, o es mucho más alto que el precio al que lo anuncian las
otras tiendas, marca el producto en rojo y explica por qué.

## 6. La entrega: lista para testear

Guarda el resultado en `~/reto-0-a-5m/radar-{AAAA-MM-DD}.md` y muestra la
tabla final, ordenada de mejor a peor:

| # | Producto | Evidencia (anuncios / tiendas / país) | Jugada | Proveedor elegido · ID Dropi | Costo | Precio | CPA máx. | Semáforo |
|---|---|---|---|---|---|---|---|---|

Debajo, por producto: los links de los anuncios, el ángulo que usan, y una
línea de "por qué sí" y otra de "qué me preocupa".

Recomienda con cuál arrancar y por qué. La decisión es del alumno.

## Cierre

> **Tu lista quedó guardada. Mi recomendación para arrancar es {producto}
> (ID Dropi {id}). Escribe `/reto-0-requisitos` para dejar todo verificado
> con ese producto, y después `/reto-1-producto` para montarle la página.**

¿Quiere testear varios? Se repite `/reto-1-producto` una vez por producto,
de a uno: cada página se revisa antes de publicar.
