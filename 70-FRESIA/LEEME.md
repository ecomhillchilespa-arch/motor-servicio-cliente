# Fresia Skin: cómo se atiende (Karla, desde el 16-dic)

Karla atiende los correos de Fresia (con el OK de Martin). **Lu** hace lo que en Alegres hace Jie: despacha, reenvía y avisa cuando a un pedido le falta un dato. Se habla con Lu en el grupo de WhatsApp «Martin-VIP-Fresia Skin», en inglés y con mensajes cortos.

## Datos
- Tienda: fresiaskin.com · correo contacto@fresiaskin.com · Supabase store_id `f5e51a03-0000-4000-8000-000000000003` · pedidos «FS#####» (más #1002, del 30-sep).
- Producto: Fresia™ Crema Triple Ácido (118 g, para el cuerpo, contra la queratosis pilaris o «piel de fresa») + libro digital «Protocolo Piel Lisa».
- Firma: «Equipo Fresia Skin». Se tutea.
- Plazo publicado: 7 a 15 días hábiles. Rastreo: `https://fresiaskin.com/apps/parcelpanel?nums=YT…` (YunExpress, y en México J&T u otras).
- Por ahora se trabaja **a mano**: Karla pega el correo en el chat, Claude arma la respuesta, y ella la manda desde el correo de Fresia o pide «mándalo» para que salga por el WF-R2 de Fresia (solo si hay una conversación abierta). El arreglo de n8n lo tiene Martin (issue #12).

## Cómo usar la crema (de la página)
1. Sobre la piel limpia y seca, de preferencia después de bañarse.
2. Masajear hasta que se absorba.
3. Dos veces al día. Con piel sensible, empezar un día sí y un día no.
4. De día, protector solar después.
Es para el cuerpo, no para la cara.

## Moldes aprobados

### F1 · «Me llegó otra marca» (aprobado por Karla el 16-dic, primer caso FS11144)
**Por qué pasa:** mientras la fábrica produce las cremas con la etiqueta Fresia, Lu envía el producto estándar, con la etiqueta del laboratorio (Lu, 15-dic; Martin dijo que sí). Es la misma crema. Reenviar no sirve, porque llegaría igual. Es como Dr. Harryi en VisionPure.
**Arreglo de raíz:** las etiquetas Fresia ya están encargadas (Martin con Lu, 14-dic). Cuando empiecen a llegar con la etiqueta Fresia, este molde deja de hacer falta.
```
Hola {nombre}, buenos días.

Muchas gracias por tu paciencia y por mandarnos las fotos, y te pido una disculpa sincera por la demora en responderte.

Revisé tu pedido #{pedido} con bodega. La crema que te llegó es nuestra Crema Triple Ácido, la misma fórmula, pero de un lote que salió con la etiqueta del laboratorio que la fabrica. Por eso el empaque se ve distinto. Puedes usarla con toda confianza.

Para que te funcione mejor, aplícala sobre la piel limpia y seca, de preferencia después de bañarte, y masajea hasta que se absorba. Úsala dos veces al día, y si la usas de día, ponte protector solar después.

Si aun así prefieres no usarla, respóndeme este correo y te hacemos la devolución completa de tu compra.

Para lo que necesites, aquí estoy para ayudarte.

Con cariño,
Equipo Fresia Skin
```
- Sin fotos ni demora: se quitan «por mandarnos las fotos» y la disculpa.
- La devolución se ofrece solo si ya se le había prometido o si la pide. Karla decide las devoluciones y las hace en Shopify.

### F2 · Falta el teléfono o la dirección para enviar (usado el 16-dic con 20 pedidos)
**Por qué pasa:** el checkout de Fresia no obliga a poner el teléfono, y Lu no despacha sin él. Lo pidió el 1-oct. El arreglo de raíz (teléfono obligatorio) está propuesto a Martin en el issue #12.
**Antes de escribir:** buscar en los correos de la clienta si ya dio su teléfono (FS11070 lo dio el 4-dic y nunca llegó a Lu).
- Solo teléfono: «La paquetería pide un teléfono de contacto para entregar, y tu pedido no lo tiene. ¿Me lo compartes respondiendo este correo? Apenas lo tenga, lo envío ese mismo día y te mando tu guía.» + «Teléfono a 10 dígitos:».
- Dirección incompleta: lo mismo, más el formulario (calle y número, colonia, código postal, ciudad, estado, referencias, teléfono).
- Cuando responde: mensaje a Lu `#FS… phone: …` y confirmación a la clienta («Ya se lo pasé a bodega, sale en estos días, apenas tenga tu guía te la mando»).
- Textos completos: `scratchpad/fresia_tel.py` del 16-dic.

## Pedidos con algo pendiente (16-dic)
- **Esperan teléfono o dirección:** #1002, FS11134, 11155, 11214, 11252, 11302, 11305, 11365, 11438, 11474, 11547, 11549, 11550, 11554 y 11579.
- **Ya respondieron y se le pasó a Lu (16-dic):** FS11476 (teléfono), FS11253 (dirección completa y teléfono), FS11245 (teléfono). Esperar sus guías.
- **FS11213:** Ana mandó la dirección completa en Mérida y se le pasó a Lu para el reenvío (16-dic). Se le pidió confirmar el teléfono.
- **FS11070:** teléfono pasado a Lu el 16-dic. Esperar su guía.
- **FS11452:** la dirección queda fuera de zona. Se le pidió otra dirección o, si no tiene, se le ofrece la devolución.
- **FS11249:** Lu lo está reenviando a Querétaro (4-dic). Pedir la guía.
- **FS11064:** dice que le faltó 1 crema del 2x1, pero Lu dice que compró 1 (pagó $649, el precio de 1). Falta decidir.

## 23-dic (Karla con Claude)
- **FS11474:** respondió el 16-dic en la noche con su teléfono (6461514456) y pregunta si se puede mandar a otra dirección. Sigue en origen, así que se puede: se le pide la dirección completa y se le pasa a Lu.
- **FS11249:** avisó el mismo día de la compra (11-nov) que la dirección estaba mal y se entregó en Tonalá el 26-nov. Quiere que se le mande de nuevo a Querétaro (Campanario de San Agustín 147, El Campanario, CP 76146). Lu dijo el 4-dic que lo reenviaba: falta la guía.
