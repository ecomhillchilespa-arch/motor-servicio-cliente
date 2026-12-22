# Rutina diaria de correos (Karla, desde el 1-dic)

*Karla, 1-dic: «quisiera llevarlo todo en Notion, crear las respuestas predeterminadas y aprobarlas para enviar, para crear la memoria del motor y no perder el hilo: tener todo en un solo lugar».*

**Modo: REAL** (desde el 2-dic, Karla: «pásala a real»). Se cargan los textos en `sac_respuestas` (K3 los sube a Notion), se cierran las conversaciones que no necesitan respuesta y se ponen al día las gestiones con Jie. Todo sale con el «✔ Enviar» de Karla, **salvo los 4 moldes de «Envío solo» (abajo), que desde el 3-dic Karla encendió para que salgan sin su marca.**

## Envío solo (Karla, 3-dic: «Sí, enciéndelo»)
*Prueba en seco del 3-dic: del 30-nov al 3-dic Karla mandó unos 157 correos de estos moldes y solo cambió el texto de 1. Pero el 23 % de los que recibieron una guía nueva volvió a escribir, sobre todo los del 1-dic, porque se mandó antes de que la guía despegara.*

Un texto **sale solo** únicamente si cumple **todo** esto. Si falla una sola condición, va a Notion como siempre:
1. El molde es uno de estos: **«¿dónde está?»** (con guía que se mueve), **guía nueva de J&T**, **etiqueta Dr. Harryi** o **libro digital**.
2. **Cualquier país** (Karla, 3-dic: «también los que no sean de México, siempre y cuando se ajusten al molde y a las condiciones»), con las reglas de cada país:
   - **México:** guía de Jie que no está en Shopify → enlace de J&T con la JMX; guía en Shopify → enlace de la tienda.
   - **Colombia, Perú, Uruguay y España:** solo el enlace de la tienda (`/apps/parcelpanel?nums=GUIA`), nunca J&T ni nada de los 4 dígitos del teléfono. **Sin fecha** si no hay plazo medido para ese país. La guía tiene que verse en ese enlace con movimientos; si no, va a Notion.
   - El saludo por país lo pone `ops_alegres_saludo_pais`.
3. En el último correo de la clienta **no** hay pedido de reembolso, devolución o cancelación, ni pregunta de salud, ni cambio de dirección, ni enojo fuerte («estafa», «fraude», Profeco, abogado). Ante la duda, va a Notion.
4. El nombre es de una persona (no «BBVA», ni empresas, ni apodos).
5. **Guía nueva:** la guía ya **despegó** (en yuntrack dice «International flight has departed» o algo posterior) y el texto trae el párrafo de que J&T muestra los avances cuando lo recibe en México. Si la guía todavía está en bodega o en el aeropuerto, va a Notion o espera al día siguiente.
6. No hay otra gestión abierta con Jie para ese pedido, y nadie le respondió después de su último mensaje.
7. Pasa `scripts/revisar_borrador.py` y `ops_alegres_revisor(texto)` sin errores.

**Cómo se encola** (en vez de dejarlo para Notion), con el mismo saludo por país que usa K1:
```sql
update sac_respuestas set
  texto_para_karla = :texto,
  para_karla_nota = 'SALIÓ SOLO (molde ' || :molde || ', 3-dic). ' || :nota,
  para_karla_at = now(),
  texto_enviado = ops_alegres_saludo_pais(:texto, ops_alegres_pais(:pedido)),
  mensaje_id = :ultimo_mensaje_de_la_clienta,
  estado = 'en_cola', origen_envio = 'auto', editado_bool = false, updated_at = now()
where id = :id and estado = 'esperando_humano' and ops_alegres_revisor(:texto) is null;
```
WF-R2 lo manda en menos de 3 minutos. **En el reporte** se listan aparte los números de pedido que salieron solos, por molde, para que Karla los revise. Si Karla corrige algo de un molde que salió solo, ese molde vuelve a pasar por Notion hasta que ella diga otra cosa.

## Horario
- **8:00, redes:** Karla pega los comentarios en su Claude y se responden con `60-REDES/memoria-redes.md` (todavía no llegan solos; ver issue #3 de Martin).
- **9:00, correos:** esta rutina corre sola (tarea programada «rutina-diaria-correos»). Karla después solo revisa su Notion «✅ Tareas de Karla» y marca «✔ Enviar».

## La meta
**Toda conversación que espera respuesta llega a Notion**, con texto listo o con una propuesta. Nada queda guardado en el motor sin que Karla lo vea.

## Pasos (en este orden)
0. `git pull`. Leer `CLAUDE.md`, `00-REGLAS/memoria-del-motor.md`, `00-REGLAS/voz.md`, `00-REGLAS/soluciones.md` y `EN-QUE-ESTAMOS.md`.
1. **Aprender de lo que Karla cambió ayer.** En `sac_respuestas`, las filas enviadas desde ayer con `texto_para_karla` distinto de `texto_enviado`: anotar en `00-REGLAS/memoria-correos-karla.md` qué cambió (antes → después, por qué si se entiende). Si el mismo cambio se repite 2 veces, proponerlo como regla en el reporte.
2. **Leer el Sheet de Jie** («Alegres - Address changes for Jie», Drive de contacto@, bajarlo en CSV). Columna «Done? (Yes/No)»: Yes → gestión `jie_hecho` (con la guía de «Jie's comment» si la hay); No → `jie_no_puede` con su comentario.
3. **Sacar la cola:** `sac_respuestas` en `esperando_humano`, sin `texto_para_karla`, store Alegres. Para cada una: el hilo completo (`correos`), el pedido (`ordenes`, `ops_alegres_datos_envio.pais`), las gestiones con Jie y el rastreo (`tracking_eventos`).
4. **Revisar el rastreo de hoy** en yuntrack.com (`/parcelTracking?id=YT1,YT2,…`, esperar ~6 s y leer la página). Sale la guía JMX de J&T y el último evento.
5. **Clasificar cada conversación en un grupo:**
   - **Cerrar** (estado `cerrado` con `motivo_no`): solo agradece y no queda nada pendiente; ya se entregó después de que escribió; ya le respondimos después de su último mensaje.
   - **Espera a Jie:** tiene gestión abierta (`por_enviar`, `enviado`, `esperando_dato`) o la guía cambió de etiqueta («Change tracking number and relabel») y no hay guía nueva que se mueva. Va en el reporte con el mensaje para Jie listo. **Desde el 3-dic (Karla: «que lleguen»), si la clienta lleva 2 días o más sin respuesta nuestra, también va a Notion** con un texto que le da algo real: qué pedimos, a quién y qué pasa después (por ejemplo, «tu pedido no está cancelado, ya pedimos la guía nueva y apenas la tenga te la mando»). Nunca un acuse vacío. Si la clienta pide plata o cancelar, la nota empieza con «DECIDE KARLA:».
   - **Con molde:** se arma el texto (ver «Moldes») y se deja en `texto_para_karla` + `para_karla_nota` + `para_karla_at` + `mensaje_id` (= último mensaje de la clienta). K3 lo sube a Notion a la media hora.
   - **Uno por uno** (producto equivocado, vencido, cancelación, reembolso, salud, legal, sin número de pedido): se arma igual una **propuesta de texto** y la nota empieza con «DECIDE KARLA:» (o «DECIDE MARTIN:» si es salud, legal o plata fuera de `soluciones.md`), con la historia en 2 líneas y la opción recomendada. Nunca se nombra un reembolso como hecho.
   - **Sin número de pedido** (no aparece por su correo): va igual a Notion, con una propuesta y una nota que empieza con «BUSCAR EN SHOPIFY:», el correo de la clienta y lo que pide. Si en el hilo hay un nombre, número de pedido o guía, se busca primero por eso.
   - **Atraso acumulado (3-dic: 281 sin texto, 87 «uno por uno» y 67 «sin pedido» con más de 5 días):** cada día se procesan las **60 más viejas**, hasta ponerse al día. En el reporte va cuántas quedan.
     - **Va justo después de cerrar y antes de las redes y de Jie.** El 4-dic se dejó para el final y no alcanzó.
     - **La mayoría se cierra rápido:** en las 60 del 4-dic hubo 49 para cerrar (spam, vendedores, «modo confidencial» o falsos Shopify, «gracias» y vacíos de pedidos ya entregados) y solo 11 necesitaban texto, casi todos del libro digital de octubre.
6. **Todo texto pasa** `scripts/revisar_borrador.py borrador.txt mensaje_clienta.txt` (con `PYTHONUTF8=1`, archivos sin BOM). Con ERROR no se carga.
6b. **Stock de AlbaMed (Karla, 14-dic: «que me pidas el conteo que le debo pedir a Jie cada dos días, hacerlo parte de la rutina»).** Va siempre, aunque no haya correos:
   - **¿Toca pedir el conteo?** `select ops_alegres_kpi_conteo_stock();` da la fecha del último conteo de Jie en el Sheet. También se mira en «🤝 Megafulfill» si hay una fila más nueva con «Jie: en bodega», «Jie: le faltan» o una llegada en «Nota Karla» o «Respuesta» que todavía no pasó al Sheet. **Si el último conteo tiene 2 días corridos o más**, el reporte parte con «🔔 Hoy toca pedirle el conteo a Jie (último: DD-MM, hace N días)» y el mensaje listo para el WeChat de stock. Ese mensaje lleva solo stock y va separado del de pedidos de clientas (regla del 2-dic). Si Jie no respondió el pedido anterior, se agrega que etiquete a Martin en el grupo (regla del 30-nov).
   - **¿Para cuántos días alcanza?** Con el último conteo, `ops_alegres_stock_dias_albamed(fecha_conteo, en_bodega, por_despachar, llegadas_despues)`. El «por despachar» sale de la respuesta de Jie (por ejemplo, «196 units yet to be shipped»); si no lo dio, se pone 0 y se avisa que el número es optimista. **Si `alerta` es verdadero (4 días o menos)**, va en rojo arriba del reporte con su `texto` y un mensaje para Jie y Kevin que pide encargar ya, con los datos (venta diaria, días que alcanza, de pedido a bodega 9 a 11 días), sin cantidades ni pagos (reglas de `40-STOCK/LEEME.md`).
   - Mientras M1 no tenga esta alerta (falta el paso en n8n, ver `SISTEMA.md`), la rutina es la que avisa.
   - **Los jueves: pedido semanal de AlbaMed (Martin, 22-dic).** Hacer la cuenta de `40-STOCK/pedido-semanal.md` y dejar en el reporte la cantidad y el mensaje para Jie. Los miércoles, pedirle el conteo.
6c. **Contracargos de tarjeta (Martin, 15-dic).** Va siempre. Correr la consulta de `10-FLUJOS/disputas-shopify-chargeflow.md`, sección «Vigilancia diaria», y poner arriba del reporte los que vencen en 10 días o menos, con la prueba que falta. Los lunes, además, la revisión semanal de la app.
7. **Reporte para Karla** en el chat de la tarea: cuántos se cerraron, cuántos quedaron en Notion (con molde y para decidir), cuántos esperan a Jie, el mensaje para Jie listo para copiar y lo aprendido en el paso 1.
8. Anotar en `EN-QUE-ESTAMOS.md` una línea con el resumen del día, commit y `git push`.

## Redes: proponer la respuesta en cada comentario (Karla, 3-dic: «como en los correos, responder las que tienen molde y en las demás proponer la respuesta, y así alimentando la info»)
Después de los correos, la rutina revisa las filas abiertas de «✅ Tareas de Karla» con **Ref motor `rd:…`**. Se buscan por la Ref, no por el título. Para cada comentario:
1. Se lee el texto, el anuncio (VisionPure o AlbaMed) y si está oculto, y se ubica el tipo en `30-PROPUESTAS/2026-11-18-redes/06-respuestas-vigentes.md` y `60-REDES/memoria-redes.md`.
2. **Tiene molde aprobado** (precio o información, pago al recibir, Dr. Harryi, ¿es confiable?, ¿cómo se usa?, ¿cuánto tarda?, no me funcionó o positivo):
   - en «Texto para la clienta» va la respuesta pública (y la privada debajo, si el molde la lleva), rotando las versiones para no repetir en el mismo anuncio;
   - en «Nota Claude», arriba: «✅ MOLDE {tipo}: lista para publicar».
3. **Sin molde, reclamo, salud, enojo, «no me llega» o pide dinero:**
   - se arma igual una propuesta;
   - en «Nota Claude», arriba: «✍️ PROPUESTA: revísala» (o «DECIDE MARTIN» si es salud);
   - en «no me llega» se busca el pedido por lo que diga el comentario y, si no aparece, la nota pide buscarlo en Shopify.
4. **Etiquetas a amigos, emojis sueltos o comentarios entre usuarios:** se archivan solos, con la nota «sin respuesta».
5. Saludo: Meta no da el nombre, así que va «Hola,». Karla agrega el nombre que ve en Meta al publicar.
6. Todo pasa por `scripts/revisar_redes.py`. Si el revisor exige el nombre, se usa «{nombre}» para que Karla lo reemplace.
7. **Hasta que exista el paso 3 (publicar desde Notion), Karla copia la respuesta en Meta y marca «Archivar». No se marca «✔ Enviar» en las filas de redes**, porque ese botón es del correo.
8. **Aprender:** si Karla escribe en «Nota Karla» lo que cambió, se anota en `60-REDES/memoria-redes.md` («Correcciones de Karla»). Si un tipo sin molde se repite 3 veces, se proponen 3 ejemplos para volverlo molde.
9. En el reporte: cuántos comentarios llegaron, cuántos con molde listos, cuántas propuestas y cuántos se archivaron solos.

## Moldes (los aprobados; el ejemplo manda)
- «¿Dónde está?»: `voz.md` + `20-CASOS/2026-11-24-orden-eliminada-guia-nueva.md` (guía nueva / cambio de etiqueta).
- J&T salió a entregar o no encontró a la clienta: `20-CASOS/2026-11-17-datos-faltantes-y-rescate-jt.md` (B), con el chat de jtexpress.mx (botón "J&T chat", de 9:00 a 20:00) y la JMX. Nunca el WhatsApp 55 7100 1047: no existe.
- Cambio de dirección hecho por Jie: `20-CASOS/2026-11-16-cambio-direccion-retenido.md`.
- Devuelto / reenvío: `20-CASOS/2026-11-17-devuelto-a1-a2.md` y `2026-11-16-reenvio-error-nuestro.md`.
- AlbaMed atrasada: `20-CASOS/2026-11-17-albamed-atraso-stock.md`.
- Enlace: guía de Jie que no está en Shopify → J&T (`https://www.jtexpress.mx/trajectoryQuery?waybillNo=JMX…`, pide los 4 últimos dígitos del teléfono). Guía que sí está → `https://alegrestiendamexico.com/apps/parcelpanel?nums=GUIA`. Colombia, Perú, Uruguay y España: enlace de la tienda, sin fecha si no hay plazo medido.

## Reglas que no se saltan
- Disculpa con su razón si esperó más de 24 h (regla 5). Fecha solo si preguntó cuándo llega (regla 10): compra + 18 días; reenvío: salida + 11 (México) o 13 (España).
- El nombre sale del pedido o de la firma, nunca del ejemplo. Si el nombre del pedido no es de persona («BBVA», «Choy Iphone»), va a «uno por uno» para que Karla lo confirme.
- Un cambio de dirección se confirma solo con «Yes» en el Sheet o la respuesta de Jie con el número de pedido.
- Antes de mandar un enlace, la guía tiene que tener movimientos.
- Nada se envía solo: todo pasa por «✔ Enviar» de Karla. Nada desde contacto@. Nada de reembolsos ni de mover plata.
- Datos de clientas: en el reporte, solo números de pedido.
