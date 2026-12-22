---
name: reto-diagnostico
description: "Skill de servicio del Reto de 0 a 5 Millones: lee los archivos reto-{slug}.md del alumno y le dice en qué paso quedó cada producto, qué está verificado de verdad y cuál es el siguiente comando. Usar cuando el alumno diga 'dónde iba', 'qué me falta', 'se me cerró la ventana', 'estado de mis productos', '/reto-diagnostico', o cuando retome después de días sin trabajar. También sirve para detectar productos a medio montar."
---

# Reto · Diagnóstico — ¿Dónde iba?

Modo mentor: explica cada término técnico la primera vez, en una frase
simple. Si el ledger dice "primera vez", ve más despacio. **Háblale siempre de tú** ("tienes", "escribe", "mira"), nunca de vos.

Busca todos los archivos `reto-*.md` en `~/reto-0-a-5m/` (y de paso en la
carpeta actual, por si el alumno los creó antes de la convención). Para cada uno, lee el progreso y VERIFICA
lo verificable en vivo — no te fíes solo de lo que dice el archivo:

- Paso 1 marcado ✅ → confirma con `okto_landings_list` que la landing sigue
  publicada, y si hay URL, que responde.
- Paso 2 marcado ✅ → verifica que `reto-productos/{slug}/` contiene las 5
  imágenes, `copies.md` y (si declaró videos) los archivos de video.
  Carpeta vacía o incompleta = ⏳ con el detalle de qué falta.
- Paso 3 marcado ✅ → confirma con el MCP de Meta que las campañas existen y
  muestra su estado real (borrador / pausada / activa / rechazada) y el gasto
  si ya corre. Una campaña en borrador no aparece en la lectura normal: si
  no la encuentras, búscala con `ads_get_ad_entities` y `object_state=draft`
  antes de decir que no existe.

Muestra una tabla, un producto por fila:

| Producto | País | Paso 0 | Paso 1 | Paso 2 | Paso 3 | Siguiente |
|---|---|---|---|---|---|---|
| {nombre} | CO | ✅ | ✅ | ⏳ videos | — | `/reto-2-creativos` |

Y debajo, para el producto más avanzado, el "siguiente paso" en una frase
con el comando exacto.

Si NO hay ningún archivo `reto-*.md` → el alumno no ha empezado:

> Todavía no tienes productos en el reto. Escribe `/reto-0-requisitos` para
> arrancar con tu primer producto.

Si un archivo dice ✅ pero la verificación en vivo falla (landing caída,
campaña que no existe), dilo claro y ofrece el paso para repararlo. Nunca
reportes verde algo que no comprobaste en vivo.

Si hay campañas ACTIVAS, agrega el mini-informe de operación:
- Gasto acumulado vs presupuesto diario (¿ya llegó a 3-4× sin ROAS 1? →
  recuerda la regla de matar).
- Recordatorio: el ROAS de Meta es valor de pedido, no plata cobrada —
  cruzar con entregas reales en Dropi.
- Y el empujón: la rutina diaria de campañas activas es
  `/reto-4-optimizacion` — si el último registro del ledger tiene más de un
  día, recuérdaselo.

Si el alumno reporta un problema DE Oktopus (algo que no carga, un error de
la plataforma), canalízalo con `okto_support_ask` — es el canal oficial de
soporte y responde en la misma conversación. La documentación viva está en
oktopus.lat/docs.
