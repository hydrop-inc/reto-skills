# 🚀 Reto de 0 a 5 Millones — Skills oficiales

Tu mentor de IA para montar y operar una tienda de dropshipping contra
entrega en LATAM, paso a paso: Dropi + Oktopus + Meta Ads, guiado como si
Esteban estuviera sentado al lado tuyo.

## Instalación (2 minutos)

**1.** Instala Claude Code en tu computador → [claude.com/code](https://claude.com/code)

**2.** Abre Claude Code y escribe estos dos comandos, uno después del otro:

```
/plugin marketplace add hydrop-inc/reto-skills
```

```
/plugin install reto@hydrop-reto
```

**3.** Reinicia Claude Code. Listo.

## Lo que necesitas ANTES de empezar

| # | Qué | Dónde |
|---|---|---|
| 1 | Cuenta de **Dropi** con el link de la comunidad | dropi.oktopus.lat |
| 2 | Cuenta de **Oktopus** con tu tienda creada en TU país | oktopus.lat |
| 3 | Dropi **conectado** a tu tienda de Oktopus | Oktopus → Configuración |
| 4 | **MCP de Oktopus** conectado a Claude | No te estreses: `/reto-0-requisitos` te lo conecta — solo necesitas tu API key de Oktopus (Configuración → Plataforma de agentes → API keys). La copias y Claude la conecta: nunca la pegues en el chat. Guía completa: [oktopus.lat/docs/quickstart](https://oktopus.lat/docs/quickstart) |
| 5 | **Conector oficial de Meta Ads** conectado | claude.ai → Ajustes → Conectores → "Meta Ads" (con TU Facebook) |
| 6 | En tu Facebook: página, Instagram conectado, Business Manager, **pixel creado** y **cuenta publicitaria con método de pago** | business.facebook.com |
| 7 | (Opcional) **Pago anticipado** activado, para cobrar con tarjeta antes de enviar | Oktopus → Configuración → [Pago anticipado](https://www.oktopus.lat/app/configuracion?cat=pago-anticipado). No necesitas cuenta de Whop: `/reto-whop` te guía |

No te preocupes si te falta algo: el primer comando lo revisa TODO por ti y
te dice exactamente qué falta y cómo resolverlo.

## Cómo se usa

Abre Claude Code y escribe:

```
/reto-0-requisitos
```

El mentor te lleva de la mano. El orden es siempre:

```
/reto-buscar-producto → /reto-0-requisitos → /reto-1-producto → /reto-2-creativos → /reto-3-campana
```

En `/reto-1-producto` eliges cómo hacer tu página: con las imágenes de
Oktopus, o con `/reto-pagina-codex`, donde **Codex** (el agente de ChatGPT)
te genera las imágenes y Claude arma la página Persuasiva. Para ese camino
necesitas Codex instalado y tu cuenta de ChatGPT.

En `/reto-2-creativos` pasa igual con los anuncios: las 5 imágenes de
Oktopus, o `/reto-anuncios-estaticos`, donde primero se estudia a la
competencia y se define el mensaje, y después Codex genera una tanda de 10
a 30 anuncios en formatos distintos.

¿Ya tienes tu producto elegido? Sáltate `/reto-buscar-producto` y arranca
en `/reto-0-requisitos`.

**Para `/reto-buscar-producto` necesitas dos conexiones más** (la skill te
guía para hacerlas): una cuenta gratis de **Apify** (apify.com) y tu cuenta
de **Dropi** conectada con el MCP oficial ([dropi.co/mcp-claude](https://dropi.co/mcp-claude)).

Y con tu campaña activa, **todos los días**: `/reto-4-optimizacion`

¿Quieres cobrar también **por adelantado con tarjeta**, además del pago
contra entrega? → `/reto-whop` te guía para activar el botón **"Pagar ahora"**
en tu página de Oktopus, te ayuda a elegir el descuento y te dice cuánta
plata tienes.

¿Cerraste la ventana y no sabes dónde ibas? → `/reto-diagnostico`

## Actualizaciones

Cuando mejoremos las skills, actualiza con:

```
/plugin update reto@hydrop-reto
```

(y reinicia Claude Code para aplicar).

## Las 3 reglas de la casa

1. **La IA nunca prende tus campañas.** Todo se crea sin prender (en
   borrador o pausado) y tú lo publicas o lo activas con tu mano. Tu plata
   la controlas tú.
2. **Nada se publica en la primera pasada.** Revisa con carácter lo que la
   IA te entregue y pídele cambios. Hay dos tipos de personas: las que hacen
   lo que la IA dice, y las que le dicen a la IA qué hacer.
3. **El ROAS de Meta no es tu plata.** En contra entrega solo cobras lo que
   se entrega.

## ¿Algo de Oktopus falla?

Díselo a Claude tal cual ("no me carga la landing", "me da error al
importar") — las skills usan el canal oficial de soporte de Oktopus y te
traen la respuesta en la misma conversación. Documentación completa:
[oktopus.lat/docs](https://oktopus.lat/docs)

---

© Hydrop — material del Reto de 0 a 5 Millones para miembros de la comunidad.
