# Enlace de pago suelto con Whop (camino manual)

Solo para el alumno que quiere un enlace por producto para mandar por
WhatsApp, fuera de su página de Oktopus. Para su página NO hace falta nada
de esto: el botón "Pagar ahora" se activa en Configuración → Pago
anticipado (ver `SKILL.md`).

**Díselo antes de arrancar:** un pago hecho en un enlace suelto no crea
el pedido en Oktopus ni en Dropi, y Meta no ve esa venta. Cada pedido se
carga a mano. Acá sí necesita su propia cuenta de Whop y una llave: no es
la misma cuenta que le abre Oktopus, y el saldo va por separado.

**Comisiones** (leídas en la documentación de Whop el 11-dic-2026; antes
de decirle un número al alumno, abre la página y confírmalo, porque
cambian):
- Tarjeta en Argentina, Chile, Colombia, Costa Rica, Guatemala, México y
  Uruguay: 2,9 % + US$0,30 por pago aprobado. República Dominicana y
  Perú: 4,9 % + US$0,30. Estados Unidos, Canadá, Unión Europea, Reino
  Unido y Australia: 2,7 % + US$0,30.
- Encima se puede sumar 1,5 % (pago procesado en Estados Unidos con
  tarjeta de otro país) y 1 % por cambio de moneda (2 % en Argentina).
  Según Whop, un precio en moneda local de Latinoamérica normalmente suma
  ese cambio de moneda.
- Si el país del alumno no está en esa tabla, no adivines: mándalo a la
  página.
- Fuente: docs.whop.com/payments-and-billing/fees/regional-fees y
  docs.whop.com/fees (ahí están también los costos de retiro).

Qué se puede vender: docs.whop.com/trust-and-safety/trust-safety-overview/what-is-not-allowed-on-whop.
Si el producto del alumno es de salud o suplementos, que lo lea antes.
Esta skill no configura impuestos.

## Reglas de plata

1. **La llave de API es una contraseña.** Quien la tenga puede crear
   productos y leer los pagos de la cuenta. Nunca la repitas en pantalla,
   ni entera ni un pedazo. Nunca la escribas en un archivo del proyecto,
   en el archivo de seguimiento, en una página ni en un mensaje.
2. **La llave vive en un solo lugar:** el archivo `~/.reto-whop-llave`,
   en la carpeta personal del alumno, fuera de cualquier proyecto. Las
   llamadas la leen de ahí con `$(cat ~/.reto-whop-llave)`. Nunca uses
   `curl -v`, `--trace` ni `set -x`: imprimen la llave.
3. **Todo lo que se crea se muestra antes y se confirma.** Nombre, precio
   y moneda en una tabla, y esperas el "dale" del alumno.
4. **Nunca digas que algo quedó hecho sin el dato real que lo prueba:** el
   `id` que devolvió Whop y el enlace abierto. Si una llamada falla,
   muestra el mensaje de error tal cual.
5. **Una creación que falla no se repite a ciegas.** Primero lista lo que
   hay (puede haber quedado creado). Así no quedan productos duplicados.
6. **Esta skill no reembolsa, no retira plata, no borra nada en Whop y no
   cambia precios ya creados.** Eso lo hace el alumno en su panel.
7. **Nada de promesas de ingresos.** Ni al alumno ni en los textos que le
   escribas para sus clientes.
8. **La API de Whop cambia seguido.** Si una llamada responde que un campo
   o la versión no existe, no inventes otro: lee la referencia
   (docs.whop.com/api-reference/overview.md) antes de volver a llamar.

Todas las llamadas van a `https://api.whop.com/api/v1` con estas dos
cabeceras (la versión es la que se revisó al escribir esta skill):

```bash
-H "Authorization: Bearer $(cat ~/.reto-whop-llave)" \
-H "Api-Version-Date: 2026-12-09-3"
```

## Paso 1 — La cuenta de Whop (la crea el alumno, con SUS datos)

Pregunta: *"¿Ya tienes cuenta de Whop para vender?"*

**Si no tiene**, que la cree con el enlace de la comunidad:

**https://whop.com/start/?code=DLDNNZ**

Dile: *"Es el enlace de referido de la comunidad. La cuenta es tuya: va
con TU correo, TU nombre y TUS datos, nunca con los de otra persona."*
Si Whop le pregunta cómo va a usarlo, la opción que corresponde es la de
usar Whop solo para procesar pagos (**Use Whop for payment processing
only**). Después le pone nombre a su negocio.

**Si ya tenía cuenta**, no crea otra: seguimos con la que tiene.

**La verificación** también la hace él, en su panel: **Dashboard →
Balances → Set up Whop Payments**. Elige el país de su banco, completa sus
datos, sube su documento y agrega su cuenta para retirar. Sin
verificación no se puede retirar la plata: que la complete ANTES de
compartir un enlace de pago. Guía:
docs.whop.com/manage-your-business/manage-payouts/set-up-payouts

⚠️ Con qué enlace creó la cuenta NO se puede comprobar con ninguna
herramienta: es declaración del alumno. Anota su respuesta y la fecha en
el archivo de seguimiento. Tú no llenas formularios de identidad ni
subes documentos por él.

## Paso 2 — Sacar la llave de API (la saca el alumno, en su panel)

Dile estos pasos, uno por uno:

1. Entra a **whop.com/dashboard/developer** con tu cuenta. Es la sección
   **Developer** del panel de tu negocio.
2. En el bloque **Account API Keys**, toca **Create**.
3. Ponle un nombre que reconozcas después: `Claude Code - Reto`.
4. En los permisos NO elijas el rol **Admin**. Elige permisos a medida y
   marca solo estos seis:
   - `company:basic:read` (ver a qué empresa pertenece la llave)
   - `access_pass:basic:read` y `access_pass:create` (ver y crear productos)
   - `plan:basic:read` y `plan:create` (ver y crear precios)
   - `payment:basic:read` (ver quién pagó)
5. Crea la llave y **cópiala** apenas Whop te la muestre (empieza con
   `apik_`; después solo se ve tapada).
6. **No me la pegues en el chat.** Déjala copiada y escríbeme "listo".

Si el panel muestra los permisos con nombre en vez de código: "access
pass" son los productos y "plan" son los precios (Whop hoy los llama
*variants*). Si de verdad no encuentra los permisos a medida, puede
crearla con el rol Admin, pero entonces al terminar la borra (ver Cierre).

Cuando diga "listo", guárdala tú desde el portapapeles, sin mostrarla:

```bash
# Mac
pbpaste | tr -d '[:space:]' > ~/.reto-whop-llave && chmod 600 ~/.reto-whop-llave && pbcopy < /dev/null
# Windows (Git Bash)
powershell.exe -NoProfile -Command Get-Clipboard | tr -d '[:space:]' > ~/.reto-whop-llave
```

Comprueba que quedó bien sin imprimirla:

```bash
grep -q '^apik_' ~/.reto-whop-llave && echo "llave guardada" || echo "eso no es una llave de Whop"
```

Si dice que no es una llave, el portapapeles tenía otro texto: que la
copie de nuevo.

Si igual la pegó en el chat: guárdala en ese archivo, no la repitas y
sigue. Al terminar, recomiéndale borrarla y crear una nueva.

Otra puerta que existe: Whop tiene un conector oficial para Claude que
entra con el navegador, sin llave (docs.whop.com/developer/guides/plugins/claude-code).
Esta skill no lo usa: ese conector pide permiso de administrador sobre
todos los negocios del usuario, y acá alcanza con seis permisos.

## Paso 3 — Verificar la llave (solo lectura)

```bash
curl -sS https://api.whop.com/api/v1/accounts/me \
  -H "Authorization: Bearer $(cat ~/.reto-whop-llave)" \
  -H "Api-Version-Date: 2026-12-09-3"
```

Muéstrale al alumno una tabla con lo que devuelva: nombre de la empresa
(`title`), su identificador (`id`, empieza con `biz_`), su dirección
pública (`route`) y su estado (`status`). Pregunta textual: *"¿Esta es tu
empresa?"* Solo con su "sí" se sigue. Guarda el `biz_…`: va en todas las
llamadas que siguen.

- **401** → la llave está mal copiada, o la creó en el entorno de pruebas
  (sandbox.whop.com) y no en whop.com. Que la saque de nuevo.
- **403** → a la llave le falta `company:basic:read`.
- `status` dice `suspended` → detente y muéstrale lo que dice Whop.
- Si la respuesta trae `verification`, muestra ese estado. Si no viene, no
  lo inventes: que lo mire en Dashboard → Balances.

Después revisa los permisos, también en lectura:

```bash
curl -sS "https://api.whop.com/api/v1/permissions?resource_id=BIZ_ID&actions=access_pass:basic:read,access_pass:create,plan:basic:read,plan:create,payment:basic:read" \
  -H "Authorization: Bearer $(cat ~/.reto-whop-llave)" \
  -H "Api-Version-Date: 2026-12-09-3"
```

Cada permiso vuelve con `granted: true` o `false`. Si falta alguno, dile
cuál y que edite la llave en el mismo panel. No sigas con permisos a
medias.

## Paso 4 — Producto, precio y enlace de pago

**1. De dónde sale el precio.** Busca `~/reto-0-a-5m/reto-*.md`. Si hay
uno, toma de ahí el nombre del producto, el precio y la moneda de la
tienda. Si hay varios, pregunta cuál. Si no hay ninguno, pregúntale nombre
y precio, y avísale que el precio del reto se calcula en `/reto-1-producto`.

**2. Confirmar antes de crear.** Muestra esta tabla y espera su "dale":

| Qué | Valor |
|---|---|
| Producto (lo ve el cliente, máx. 80 letras) | {nombre} |
| Oferta (máx. 30 letras) | 1 unidad |
| Precio | {precio} |
| Moneda | {cop, usd, mxn…} |
| Pide dirección de envío | sí |
| Pregunta el WhatsApp del cliente | sí |

Pregúntale si cobra lo mismo que en contra entrega o con un descuento por
pagar antes: lo decide él. Otra oferta (2 unidades) es otro precio con su
propio enlace; arranca con una.

**3. Mirar qué hay.** `GET /products?account_id=BIZ_ID&first=50`. Si ya
existe un producto con ese nombre, usa ese `prod_…` y no crees otro.

**4. Crear el producto.** `POST /products`:

```json
{
  "account_id": "biz_…",
  "title": "Nombre del producto",
  "visibility": "hidden",
  "collect_shipping_address": true
}
```

`hidden` = no aparece en la vitrina pública de Whop; se compra solo con el
enlace. Guarda el `id` que devuelve (`prod_…`).

**5. Crear el precio** (Whop lo llama *variant*; su `id` empieza con
`plan_`). `POST /variants`:

```json
{
  "account_id": "biz_…",
  "product_id": "prod_…",
  "title": "1 unidad",
  "billing_type": "one_time",
  "currency": "cop",
  "initial_price": 89900,
  "visibility": "hidden",
  "unlimited_stock": true,
  "custom_fields": [
    { "field_type": "text", "name": "Celular / WhatsApp", "required": true, "order": 1 }
  ]
}
```

- `billing_type: "one_time"` = pago único. Nunca `renewal` acá: eso es una
  suscripción que le vuelve a cobrar al cliente.
- `initial_price` va en la moneda tal como se lee: `89900` son 89.900
  pesos, `24.90` son 24 dólares con 90. Mínimo 1 en la moneda.
- `currency` en minúsculas, la misma de la tienda.
- En las dos creaciones manda la cabecera `Idempotency-Key` con un texto
  único (por ejemplo el que da `uuidgen`). Si se corta la conexión,
  reintenta con ESE MISMO texto: Whop devuelve la respuesta original en
  vez de crear otro.

**6. El enlace.** La respuesta del precio trae `purchase_url`: ese es el
enlace de pago. Vuelve a leerlo con `GET /variants/plan_…` y muéstrale al
alumno EXACTAMENTE lo creado, con los valores que devuelve Whop:

| Producto | `prod_…` · {title} |
|---|---|
| Precio | `plan_…` · {initial_price} {currency} · pago único |
| Enlace de pago | {purchase_url} |

**7. Probar el enlace sin pagar.** Ábrelo tú (es una página pública) y
confirma que responde. Que el alumno lo abra en su celular y confirme que
ve su producto, su precio y que le pide dirección y WhatsApp. **Que no
pague todavía:** en whop.com todo cobro es plata real. Para probar un
pago completo sin plata real existe el entorno de pruebas de Whop, con
cuenta y llave aparte: docs.whop.com/developer/guides/sandbox

Si el enlace no abre el pago, hay un segundo camino: `POST
/checkout_configurations` con `{"account_id":"biz_…","variant_id":"plan_…"}`
devuelve otro `purchase_url` (la llave necesita además el permiso
`checkout_configuration:create`). Sirve también para mandar al cliente a
una página de gracias con `redirect_url`. Si tampoco abre, muestra el error
y detente.

**8. Anotar.** En `~/reto-0-a-5m/reto-{slug}.md` agrega: empresa (`biz_…`),
`prod_…`, `plan_…`, precio, moneda, enlace y fecha. **La llave no.**

## Paso 5 — Cómo usar el enlace

- **En el WhatsApp de confirmación.** Ejemplo: *"Hola {nombre}, tu pedido
  de {producto} quedó confirmado. Si prefieres dejarlo pagado ya con
  tarjeta, aquí tienes el enlace: {enlace}. Si no, lo pagas al recibir,
  como siempre."*
- **Como botón "Pagar ahora"** en cualquier lugar donde él pueda poner un
  enlace (su perfil de Instagram, un catálogo, una página propia).
- **En el texto del anuncio:** "Paga al recibir o con tarjeta". El destino
  del anuncio sigue siendo su página.

**El límite de hoy, sin vueltas (díselo así):**

1. **Un pago hecho en este enlace NO crea el pedido en Oktopus ni en
   Dropi.** Nadie despacha solo. Después de cada pago, el alumno lo ve en
   su panel de Whop (**Dashboard → Payments**) o te lo pide a ti:
   `GET /payments?product_id=prod_…&status=paid&first=20`. De cada pago
   muestra fecha, monto, dirección de envío y teléfono, sin inventar lo que
   no venga. El correo del comprador solo viene si la llave tiene además
   `member:email:read`. La respuesta del WhatsApp puede no venir por la
   API: se ve en el panel.
2. **El pedido se carga a mano en Dropi como ya pagado (SIN RECAUDO).**
   No uses `okto_order_create_cod` para esto: crea un pedido CONTRA
   ENTREGA y la transportadora le cobraría otra vez al cliente.
3. **Si el pedido ya existía como contra entrega** (el cliente pidió en la
   página y pagó después por el enlace), hay que pasarlo a SIN RECAUDO
   antes de que salga. Si sale con recaudo, le cobran dos veces.
4. Si el alumno no sabe cargar o cambiar un pedido sin recaudo, que lo
   pregunte ANTES de ofrecer el enlace: usa `okto_support_ask`.
5. **Meta no ve estas ventas:** el pago pasa en whop.com, fuera del pixel
   de su página. Whop tiene su propia conexión con Meta en el panel; esta
   skill no la configura.
6. Los reembolsos los hace el alumno en su panel de Whop.

## Cierre del enlace suelto

Anota en el archivo de seguimiento: cuenta de Whop (con el enlace de la
comunidad: sí/no, declarado), empresa, producto, precio y enlace.

Si la llave quedó con rol Admin o pasó por el chat: que la borre en
**whop.com/dashboard/developer**, y borra el archivo con
`rm ~/.reto-whop-llave`. Si quedó con los seis permisos, puede quedarse
para crear más enlaces.

Cierra con:

> **Tu enlace de pago de {producto} es {enlace}: {precio} {moneda}, pago
> único con tarjeta. Acuérdate: cada pago que entre por ahí lo cargas tú en
> Dropi SIN RECAUDO. Si quieres que entren solos, activa "Pagar ahora" en tu
> página: escribe `/reto-whop`.**
