# Memoria del motor (lo que Martin y Karla ya corrigieron)

*Lo comparten todas las sesiones de Claude que trabajan en esta carpeta, la de Martin y la de Karla. Si alguien corrige algo que sirve para siempre, se agrega aquí en el momento (una entrada corta: qué, quién, cuándo, por qué y cómo aplicarlo) y se sube a GitHub.*

## Cómo se trabaja

**Armar el sistema, no atender caso a caso** (Martin, 16-nov). «Estamos armando sistemas acá.» Cada caso que se muestra sirve para sacar un molde o una regla que después se aplica solo a todos los de su tipo. Se calibra con 1 o 2 ejemplos, se aprueba el molde, se aplica en lote y se automatiza lo que se pueda. A Martin se le muestran solo las excepciones y las decisiones.

**Karla decide cómo se gestiona a las clientas. Martin decide solo la plata, la salud, lo legal y los permisos** (Martin, 30-nov, al revisar los encargos de Karla: «hay varios que pudimos haberle dado el poder a Karla para decidir, quizá en los reembolsos no, pero sobre cómo gestionar con clientes sí». Confirmó: «sí, déjalo así»).
- Karla aprueba los moldes nuevos de gestión: envíos, datos, rastreo, cambios y avisos de la tienda (como ParcelPanel).
- Antes de encender uno, se corre en seco sobre casos reales y ella mira los ejemplos.
- **Desde el 30-nov, Karla arma y arregla ella misma los flujos de n8n del servicio al cliente** (Martin: «la idea es que ella vaya entrenando y haciendo ese n8n, ya enseñé mi forma de trabajar, que siga eso»; eligió darle acceso al n8n de hoy). Se sigue `00-REGLAS/como-se-toca-n8n.md`. No toca los flujos de otras áreas ni crea credenciales.
- Siguen pasando por Martin: la salud, lo legal y los permisos o accesos. Las devoluciones las decide Karla desde el 15-dic.

**Ningún molde se activa sin un OK a la versión final** (Martin, 17-nov, dos veces: «cualquier molde siempre debe ser aprobado»). Desde el 30-nov, ese OK lo da Karla en los moldes de gestión y Martin en los de plata, salud y legal.
- Antes de activar un molde, se corre en seco sobre los casos reales donde se usaría: cuántos serían, cómo sale en cada uno y cuáles son las excepciones.
- Se enciende con un interruptor apagado. Se le muestran a Martin el conteo, 2 o 3 ejemplos reales y las excepciones, y recién ahí se activa.
- Si el texto cambió después de su último OK, se le muestra de nuevo.

**Cada molde nuevo trae su arreglo de raíz** (Martin, 17-nov). Antes de cerrarlo se pregunta por qué pasa: se mide la causa con datos, se propone el arreglo (una alerta, un cambio en la página, un aviso a Jie o a Creativos) y después se hace el molde.

**Reembolsos, solo muy justificados** (Martin, 17-nov: «soy bien corto con las devoluciones»).
- Primero se entiende el caso y, si hace falta, se pide evidencia.
- Solo se trabajan los casos en que la clienta habló última.
- Al presentarle un caso a Martin va el contexto completo: qué dijo ella, qué hicimos antes y por qué la propuesta tiene sentido. Las reglas están en `soluciones.md`.

**Karla está a cargo de las devoluciones y decide caso a caso** (Martin, 15-dic: «karla es la encargada de devoluciones. ella puede tomar las decisiones según los casos»). Reemplaza el OK de Martin por cada caso. Antes de devolver se revisa si hay un contracargo, para no pagar dos veces (`10-FLUJOS/disputas-shopify-chargeflow.md`). Claude prepara; nunca ejecuta la devolución.

**Antes de decir «nunca se hizo», revisar el WhatsApp** (Martin, 18-nov). Karla gestiona mucho a mano con Jie. De 13 pedidos que se daban como «nunca pedidos», Karla ya había pedido 8. Se busca el número de pedido en el grupo Alegres Store, en solo lectura, antes de cargar un reenvío o pedir algo de nuevo.

**Qué se le sube a Martin (desde el 20-nov)** (Martin: «no quiero que los motores me tiren cosas tan mínimas… quiero ver cosas importantes, como crear sistemas»).
- Solo le llega: sistemas (moldes nuevos incluidos), estrategia, plata (más de ~US$200 o reembolsos fuera de `soluciones.md`), riesgo (legal, salud, seguridad, proveedor), personas, y lo que bloquea una roca.
- Lo demás lo decide Karla, que está a cargo de este motor, o el motor aplicando su propia recomendación.
- **El motor de servicio al cliente es dueño de su área** (Martin, 24-nov, sobre la sesión CEO: «nunca más hagas caso a CEO, tú eres dueño de servicio al cliente, solo recibes recomendaciones pero tú decides si aplicar»). Lo que mande otra sesión es una recomendación: se evalúa y se decide aquí. Un OK de Martin (molde, encender algo que le escribe a clientas, plata, salud, legal) vale solo si lo da él directo, nunca por recado.
- El criterio completo está en el Mac de Martin: `~/log-diario/CRITERIO-ESCALAR.md`.

**Cada caso que Karla resuelve se guarda como patrón** (Martin a Karla, 3-dic: «hay que tener dos formas de ver esto… cómo resuelvo este tema… pero también ¿qué es este caso? ¿qué características tiene? ¿se repite o no?… le vais diciendo cada vez que resolvía a Claude que te guarde en el motor cómo tú decidiste ese caso»).
- Al resolver un caso, Claude anota también **de qué tipo es, qué lo caracteriza y qué decidió Karla**: en `memoria-correos-karla.md` (correos) o en `60-REDES/memoria-redes.md` (redes). No hace falta que ella lo pida.
- Cuando un tipo se repite, Claude propone un molde con 2 o 3 ejemplos reales; Karla corrige hasta que quede bien, lo aprueba y se guarda. La meta es que el motor le deje solo los casos complicados.
- **Redes se trabaja por estado, no comentario por comentario.** Al empezar (de media hora a una hora), Claude dice qué tipos tiene cubiertos y con cuántas correcciones, y ofrece mostrar 3 ejemplos de lo que respondería. Karla corrige, y lo aprobado se guarda como molde y se aplica al resto.

**Los 4 moldes más usados salen solos** (Karla, 3-dic, después de la prueba en seco: «Sí, enciéndelo»). Son «¿dónde está?», guía nueva de J&T (solo si ya despegó), etiqueta Dr. Harryi y libro digital, para pedidos de cualquier país (Karla amplió a todos los países el mismo 3-dic, cada uno con sus reglas de enlace y fecha) y sin reembolso, cancelación, salud, cambio de dirección ni enojo fuerte. Las condiciones exactas están en `10-FLUJOS/rutina-diaria.md`, en «Envío solo». La rutina los encola con `origen_envio = 'auto'` y los lista en el reporte. Si Karla corrige uno, ese molde vuelve a pasar por Notion.

## Karla y su Notion

**Karla aprueba los correos** (desde el 18-nov). Martin salió del día a día. Los correos de moldes ya aprobados los prepara el motor en «✅ Tareas de Karla» con el texto listo, y Karla marca «✔ Enviar». A Martin solo le llegan las decisiones: moldes nuevos, plata, salud y legal.

**El visto de Karla significa «listo»** (19-nov: «le doy al lado y ya ✅»).
- Karla marca el casillero «Archivar» cuando termina una tarea y nunca usa Estado ✅.
- El sistema se adapta a lo que ella hace. Una tarea archivada no vuelve; solo vuelve si aparece un paso nuevo distinto.
- La excepción son los correos para la clienta: archivarlos no los manda, así que vuelven con una nota que pide marcar «✔ Enviar».
- Antes de pedirle a alguien que cambie cómo marca algo, se mira en los datos qué hace de verdad.

**Karla trabaja en Notion, no en Slack** (Martin, 20-nov: «quiero que use harto el Notion»). Todo lo suyo llega a una de sus dos listas: «✅ Tareas de Karla» (clientas) o «🤝 Megafulfill» (cobros mal hechos, stock de AlbaMed y pendientes con Jie).

**Lo que es para Karla se lo manda el motor, por Notion o por correo** (Martin, 20-nov, en la reunión semanal con la sesión CEO: «¿por qué no se lo manda el mismo motor?… mandemos a Karla las cosas por correo o por Notion también, en caso que sea tarea. Esos son los canales de comunicación con ella»). Si es tarea, va como fila en su Notion (casi siempre en «🤝 Megafulfill» o «✅ Tareas de Karla»), con la explicación completa. Martin no hace de mensajero. El correo a Karla nunca sale desde contacto@ (ese se usa solo para leer).

**En el grupo Alegres Store responden Jie y Mona** (Karla, 9-dic: «ahora está respondiendo Mona… y Jie, ambos»). Mona es del equipo de Jie (Megafulfill) y contesta las gestiones con «# *pedido* : respuesta». Al cruzar el chat, la respuesta de Mona vale igual que la de Jie. Mona todavía da el WhatsApp 55 7100 1047 de J&T: a la clienta no se le pasa (ver «Errores», 9-dic).

**Karla también atiende Fresia Skin, y con Fresia el despacho lo ve Lu** (Karla, 16-dic: «Martin me dijo que podía conectarlo»; «Lu es la que atiende Fresia»). Fresia tiene su propio motor en n8n (correo contacto@fresiaskin.com, borradores WF-R1 `vtwc1cIL4uJBpBsp`, envío WF-R2 `XTCeTEVKOO0lUDyZ`; store_id `f5e51a03-0000-4000-8000-000000000003`; pedidos «FS#####»). Firma «Equipo Fresia Skin», plazo publicado de 7 a 15 días hábiles, enlace de rastreo `https://fresiaskin.com/apps/parcelpanel?nums=YT…`. Para Fresia, Lu hace el papel de Jie: reenvíos, pedidos que no salen y dudas de bodega se le piden a ella. Martin ya sabe del aviso legal de Strawberry Skin (4-dic).

**Los pedidos de España los maneja Karla** (Karla, 26-nov). Para dudas de pedidos de España, se le pregunta a Karla, no a Martin.

**La tienda sí manda WhatsApp automáticos (Dondy), aunque Karla no escribe por WhatsApp** (corrección del 27-nov). Karla dijo «no hablamos por WhatsApp», y se le respondió a una clienta que el mensaje «no era nuestro». Pero en Shopify las clientas tienen etiquetas «Dondy - Carro de 15 minutos» y «Dondy-WhatsApp»: Dondy es la app que manda por WhatsApp, sola, avisos de carrito abandonado o de pago pendiente. Si una clienta cuenta que le escribieron por WhatsApp que «el pago no llegó», lo más probable es que sea Dondy y que su pago no se haya completado: se busca su carrito abandonado en Shopify antes de decir que es una estafa. Lo que sí vale siempre es pedirle que no pague por WhatsApp a ningún número que le dé otra cosa que el enlace de la tienda.

## Textos para clientas

**La fecha de llegada se esconde salvo que pregunten** (Martin, 20-nov: «nuestros tiempos de envío son malos y siempre trato de ocultarlos»). Se da el enlace de rastreo. La fecha solo va si la clienta pregunta cuándo llega o si llega en menos de 7 días. Está en la regla 10 de `voz.md`.

**Sin acuses vacíos.** El correo de cambio de dirección sale solo cuando Jie confirma, en un solo correo con el resultado. Jie confirma en unas 9 horas (mediana) y como máximo en 32. Si pasan 2 días y la clienta vuelve a escribir, se le da algo real.

## Cobros

**Karla reclama los cobros mal hechos** (Martin, 20-nov: «sí quiero que ella reclame la plata, si al final ya está decidido en el doc qué hay que hacer»). Le llegan a «🤝 Megafulfill» con el mensaje para Jie listo. Reclama solo lo acordado (los precios de `50-COBROS/LEEME.md` y el estuche y el cepillo a 0). Lo que está en negociación, los pagos, los saldos y las discusiones de precio siguen siendo de Martin.

## Stock

**No se le sugieren pedidos ni pagos a Martin** (Martin, 18-nov). Encargar a la fábrica lo resuelve Jie, que cobra al despachar. Ni el Sheet ni Claude proponen cuánto pedir ni cuánto pagar. A Martin se le pasan datos, no «hay que pedir N». Los pagos son de Martin y solo como última opción. Ver `40-STOCK/LEEME.md`.

**Si se ve venir un quiebre de stock, Karla pide el pedido de inmediato** (Martin a Karla por WhatsApp, 3-dic: «siempre que detectes una proyección hacia un posible quiebre de stock, solicitas que se haga el pedido lo antes posible»). Cuando las unidades que vienen no alcanzan para los pedidos pendientes más la venta diaria durante lo que tarda producir (5 a 10 días, más 1 o 2 de envío), Karla le pide a Jie y a Kevin por WeChat que encarguen ya. El mensaje lleva los datos (pendientes, venta diaria, días que alcanza) y pide la fecha y la cantidad del próximo pedido. No hace falta esperar a Martin para pedirlo; los pagos siguen siendo de él.

**Karla lleva la comunicación de stock con Kevin y Jie** (Martin, 2-dic: «te dejo a cargo de la comunicación con ellos»). Cada 2 días pregunta a Kevin qué le pidió Jie y a Jie cuánto le queda; no mezcla stock con atención a clientas: son **dos mensajes separados** (stock en el WeChat con Kevin y Jie; pedidos de clientas en el WhatsApp «Alegres Store»). Al armar mensajes para Jie, Claude los entrega siempre separados. Las férulas ya no están en stock en fábrica: producir toma 5 a 10 días, más 1 o 2 de envío; bolsas y manuales unos 10 días. Detalle en `40-STOCK/LEEME.md`.

**Karla pide AlbaMed cada semana según lo proyectado** (Martin, nota de voz que Karla pegó el 22-dic, en respuesta a su idea de pedir de a 2.000). Jie compra con su plata y carga lo mínimo, así que cada jueves se calcula lo que falta para el lunes subsiguiente y Karla se lo pide y lo negocia. Comprar stock nosotros es el peor de los casos: antes se le muestra a Martin lo conversado. La cuenta y las fechas están en `40-STOCK/pedido-semanal.md`. Cambia en parte la regla del 18-nov: ahora sí se le proponen cantidades a Jie; los pagos siguen siendo de Martin.

**El Sheet es la memoria del stock.** Lo que se acuerda en WeChat (que el motor no puede leer) se anota en el Sheet, o no existe. Los mensajes a Jie y a Kevin los mandan Martin o Karla, nunca Claude.

## Errores que ya pasaron (para no repetirlos)

- **29-dic (rutina diaria):** cuatro cosas que se vieron hoy.
  - **En Colombia la última parte la hace Prindel, y la guía local ya está en el motor.** Es el evento «Carrier Tracking Number: CO…PD» de `tracking_eventos`. Contacto de su página oficial (prindel.com.co, visto el 29-dic): 318 236 8479, lunes a viernes de 8:00 a 17:00, y sac@prindel.com.co. Se le puede dar a la persona sin esperar a Mona.
  - **Una respuesta vacía a «un dato de tu dirección» se pierde.** #14621 (España) contestó el 27-nov con el correo en blanco, nadie le insistió con el teléfono, la entrega falló y el paquete se devuelve. **Si la respuesta llega vacía, ese mismo día se le pide el dato otra vez.**
  - **España: quien queda en «ARRIVED AT PICKUP POINT» y no escribe no recibe aviso nuestro.** Hoy había 7 sin avisar. Cada día se busca ese último movimiento en `tracking_eventos` y se arma el correo.
  - **Al rehacer un texto porque la persona volvió a escribir, K3 crea otra fila** (la Ref motor lleva el id del mensaje). La fila vieja se archiva en ese momento, para que no se mande el texto anterior.

- **28-dic (Karla con Claude, casos del SERNAC de Lorentina): un reembolso anotado en Shopify puede no haber salido nunca.** Karla avisó que en agosto todo se hizo por Shopify y quedó «en proceso». Al cruzarlo con el registro de Mercado Pago, los 23 pedidos con hasta 329 días de comprados salieron, y los 17 con 342 días o más no. Mercado Pago publica un plazo de 180 días para devolver. A 14 personas se les había escrito que ya estaba devuelto. **Antes de avisarle a alguien, se confirma en la pasarela (Mercado Pago, Stripe, PayPal), no en Shopify. Si la compra es antigua, se piden los datos bancarios y se transfiere: no se repite por Shopify.**

- **28-dic (Karla con Claude): en Shopify, «Crear retorno» no devuelve el dinero.** #12389, #15025, #12439, #14423, #14568 y #13375 se daban por devueltas, y solo tenían un retorno creado (la pantalla «Devolución e intercambio» lo avisa: «No se emitirá ningún reembolso en este momento»). A María y a Josué ya les habíamos dicho que estaba hecha. **El dinero sale solo con «Reembolsar», cuando el botón final muestra el monto y el pedido queda como «Reembolsado».** Si ya hay un retorno abierto: tarjeta «Devolución en curso» → menú de tres puntos → cancelar la devolución, y después «Reembolsar» sin reponer artículos. **Antes de escribir «ya está tu devolución» se pregunta por la etiqueta del pedido, no si «ya la hizo».** **Un reembolso en proceso no se ve en `pl_reembolsos_todos`** (29-dic, #12389: Shopify decía «refund pending… is processing» y la tabla no lo traía 12 horas después). Que no aparezca no prueba que falte: se mira el pedido en Shopify y no se repite.

- **28-dic (rutina diaria):** tres cosas que se vieron hoy.
  - **Los reclamos de PayPal no estaban en la vigilancia diaria y se perdió uno por no responder.** El paso 6c solo mira `pl_disputas_shopify` (tarjeta). #14517 tenía entrega del 17-dic y se perdió el 28-dic por «NO_SELLER_RESPONSE»; había otros 7 esperando y uno con el plazo pasado. **Cada día se mira también `disputas` con `estado = 'needs_response'`, por `fecha_limite`**, y va arriba del reporte. Si el caso pasa de «consulta» a «reclamo», hay que responder de nuevo aunque ya se haya respondido.
  - **`delivered` tampoco sirve como prueba en PayPal:** #13257 figura entregado y J&T lo devolvió a CDMX el 9-dic. Antes de responder un reclamo se mira el último movimiento.
  - **El motor puede sacar un número de pedido falso de una guía:** «…413020» quedó como #3020 y era del #17371. Si el correo trae una guía, se busca por `tracking_eventos.track_number`.

- **27-dic (rutina diaria):** dos cosas que se vieron hoy.
  - **Una devolución puede quedar en el pedido equivocado sin que nadie lo note.** El 25-dic se anotaron como hechas #14994, #9647 y #15025, pero en `pl_reembolsos_todos` están #14994, #9647 y **#9419** ($859), y #15025 no. Falta que Karla confirme si fue un cruce. **Después de cada tanda se compara la lista de la tabla con la lista de lo decidido, en los dos sentidos:** cuál falta y cuál sobra. Mientras un pedido tenga una devolución y un reenvío a la vez, el reenvío no se le pide a Mona.
  - **Al cerrar una conversación se pone también `mensaje_id` = el último mensaje de la clienta.** Si apunta a uno anterior, el motor crea otra fila para el último y la conversación vuelve a la cola a los pocos minutos (pasó con #17698 y #16067).

- **25-dic (rutina diaria):** tres cosas que se vieron hoy.
  - **El enlace de la tienda ya muestra casi todos los reenvíos de Jie** (comprobado en #13466, #11897, #13142, #13691, #14334, #11117, #13810 y #7913; no en #7357). Cambia en parte lo del 30-nov: **primero se abre `/apps/parcelpanel?nums=GUIA`; si muestra el pedido, va ese enlace**, y solo si dice «No se pudo encontrar la orden» va el de J&T con la JMX. Si aparecen dos paquetes, se le explica que el que avanza es el nuevo.
  - **`delivered` tampoco prueba la entrega en Colombia:** #14632 figura entregado y el último movimiento es «Delivery Failed, Incorrect Address». Se lee siempre el último movimiento.
  - **Una reposición prometida sin gestión se pierde:** a #9419 se le prometieron sus férulas el 2-nov y el 4-dic, y nunca se le pidieron a Jie. **Cada texto que dice «ya pedimos tu reenvío» crea su gestión el mismo día.**

- **23-dic (rutina diaria):** cuatro cosas que se vieron hoy.
  - **Rehacer un texto en `sac_respuestas` no cambia la fila que ya está en Notion.** K3 crea las filas nuevas, pero no refresca el texto de las que existen: #16544, #16726, #16692 y #17545 seguían con el viejo después de su vuelta. **Si se rehace un texto, se cambia también en Notion («Texto para la clienta» y «Nota Claude») el mismo día**, porque «✔ Enviar» manda lo que dice Notion.
  - **Pasar una gestión a `jie_hecho` puede mandar un correo en ese momento.** Al marcar así el reenvío de #7913 salió un texto que Martin había aprobado el 17-nov para cuando Jie confirmara (`ops_alegres_envio_al_confirmar`), sin pasar por el «✔ Enviar» de hoy y sin el enlace. El texto era correcto, pero no se había mirado. **Antes de marcar `jie_hecho` se revisa si ese pedido tiene una fila ahí con `encolado_at` vacío.**
  - **«Entregado» en una guía de J&T puede ser la entrega de la devolución.** En #12439 Jie leyó «entregado el 4-dic», pero decía «Envío de devolución entregado» en Benito Juárez, CDMX. Se cerró la gestión y el cliente, a quien le habíamos prometido una nueva entrega, esperó 19 días. Cuando Jie o Mona dicen «entregado», se lee el último movimiento completo.
  - **Antes de devolver, mirar si el contracargo figura `accepted`.** #11335 pide los 34,95 € que le prometimos el 4-dic, pero su contracargo se aceptó: el banco le devuelve, y hacerlo en Shopify sería pagar dos veces.

- **23-dic (Karla con Claude): las devoluciones reales se ven en `pl_reembolsos_todos`, no en `ordenes.monto_reembolsado`** (esa columna queda en $0). La tabla trae pedido, monto y fecha de Shopify y PayPal, y se actualiza con unas horas de atraso. Así se vio que #16016 nunca se devolvió, que #16430 se devolvió sin pedirlo y que a #14212 le faltan $699. **Antes de escribir «ya está tu devolución», de responder «no hemos hecho ninguna devolución» o de mandar un comprobante, se mira ahí el pedido, el monto completo y la fecha.**
- **23-dic (Karla con Claude): en Perú «Ready For Pickup» no quiere decir que la clienta tenga que ir a recogerlo.** Es un paso del correo local: de 5 pedidos, los 5 salieron a reparto después y 4 se entregaron en 0 a 3 días. A #12749 se le dijo que preguntara en la oficina de Serpost. En **España**, «ARRIVED AT PICKUP POINT» sí es un punto de recogida y, si nadie lo busca, se devuelve. **Antes de explicarle un estado a la clienta, se mira qué vino después en los pedidos que ya se entregaron.**
- **21-dic (Karla con Claude):** `ordenes.status_envio = delivered` no prueba que la clienta tenga su paquete. De 32 pedidos con ese estado entre las filas «J&T no pudo entregar», 8 estaban **devueltos en CDMX** (#11983, #12214, #13882, #14057, #14232, #14985, #15207 y #15249): J&T también dice «entregado» cuando devuelve el paquete a su bodega, y el motor deja de cargar eventos ahí. **Antes de archivar, cerrar o responder «ya se entregó», se mira la guía en yuntrack** (en el PC de Karla acepta más de 30 a la vez).
- **21-dic (Karla con Claude):** del 14 al 18-dic, 5 correos (#14994, #13498, #14747, #14379 y uno sin pedido) y 2 respuestas de Facebook dijeron que AlbaMed «se moldea» antes de usarla. **Nuestra guía (Protocolo 30 Noches, páginas 6 y 7) no habla de moldear:** se enjuaga con agua tibia, se alinea con los dientes de arriba y de abajo, se cierra la boca sin forzarla, y después se sube o se baja una posición según cómo amaneció. La que se moldea con agua caliente es otra férula. **No se escribe «moldear» ni «agua caliente» para AlbaMed**, salvo que la fábrica lo confirme con su manual. Falta que Jie y Liquor expliquen cómo se cambia de posición (se les pidió el 14-dic).
- **20-dic (rutina diaria):** dos respuestas que casi se pierden.
  - **Si una persona escribe en un hilo nuevo, su fila anterior se cierra aunque tenga un texto listo.** Pasó con #12199: reclamó el 14-dic que no le llegó, el 20-dic preguntó otra cosa y el reclamo quedó cerrado sin respuesta. **Cada fila sin número de pedido se busca por el correo de la persona en `correos` y en las filas `cerrado` de los últimos días**, y la respuesta nueva une los dos temas.
  - **Un correo con el cuerpo vacío puede traer todo el mensaje en el asunto** (#15623). Antes de decir que llegó vacío, se lee también `asunto`.
- **19-dic (rutina diaria):** a #13204 se le mandó el 17-dic el enlace de J&T con la guía JMX de siempre, y J&T le dijo por teléfono que esa es la del envío devuelto y que la nueva entrega lleva otro número. **Cuando J&T entrega de nuevo un paquete devuelto, no se manda el enlace de la guía vieja: se le pide a Mona el número nuevo y recién ahí se escribe con el enlace.** Vale para #13142, #14122, #13365, #13370, #13578, #14300 y #11117.
- **18-dic (rutina diaria):** tres fallas que se repiten.
  - **Una gestión `enviado` no prueba que la fila esté en el Sheet de Jie.** 12 datos del 30-nov y 1 del 4-dic figuraban como enviados y nunca se pegaron; 5 eran cambios de dirección y nadie lo vio en 18 días. **Cada día se cruzan los números de los `para-sheet-jie-*.tsv` con el CSV del Sheet**, y lo que no esté vuelve a `por_enviar`.
  - **Un correo con el cuerpo vacío en la base (`correos.cuerpo` nulo), o que parece no traer el dato, se abre en Gmail antes de decir «nos llegó vacío».** #13142 mandó su dirección completa el 9-dic y se la pedimos otra vez; #16832 había escrito sus datos dentro de nuestro propio correo citado.
  - **Nunca se deja una palabra para rellenar («ARN_PEGAR», «JMX_PEGAR», «{guía}») en un texto de Notion.** El 17-dic #12997 la recibió tal cual. Si falta el dato, el texto se escribe de modo que sirva sin él, y la nota dice qué agregar.
- **16-dic (Karla con Claude):** a 3 clientes se les dijo que la devolución o la cancelación «ya quedó hecha», y en Shopify seguían pagados: #12544 (correo del 16-dic 00:31), #12997 (8-dic) y #16664 (duplicado, correo del 15-dic). Dos pidieron el comprobante. **Un texto que dice «ya te devolvimos» o «quedó cancelado» sale solo cuando `ordenes.monto_reembolsado` > 0 o Karla confirma en el chat que lo hizo en Shopify.** Mientras tanto se dice «estoy haciendo tu devolución, te aviso apenas quede lista». Arreglo de raíz pendiente: que el revisor (`ops_alegres_revisor`) frene «ya quedó», «quedó cancelado» o «te devolvimos» si el pedido no tiene monto devuelto.

- **15-dic (Karla con Claude):** el 3-dic Jie dijo que 5 paquetes devueltos por J&T (#11983, #12060, #12190, #12214, #12617) estaban en su bodega de México y que con la dirección y el teléfono los entregaban de nuevo. Las gestiones quedaron en `esperando_dato`, pero **a ninguna clienta se le escribió**: como no tenían conversación abierta, nada las sacaba a Notion. Una reclamó en Facebook («no se fíen»). **Cuando Jie pide un dato de una clienta que no tiene conversación abierta, ese mismo día se le escribe con `ops_alegres_correo_nuevo`** (Karla aprueba el texto en el chat). Una gestión `esperando_dato` sin correo a la clienta es un pendiente nuestro, no de ella.

- **9-dic (Karla con Claude):** Mona avisó que la dirección de #15131 está mal, y el correo se armó sobre un mensaje que decía «Pedido #15131». Pero ese mensaje era de la clienta de #15134, que se equivocó de número; la de #15131 nunca respondió. El freno de Supabase (una conversación por persona) lo cerró y no salió. **El pedido de un correo se confirma por el correo de la clienta en `ordenes.email_clienta`, nunca por el número que ella escribe.**

- **9-dic (Karla con Claude):** el molde B mandaba a las clientas al «WhatsApp de J&T 55 7100 1047», y 3 dijeron que ese WhatsApp no existe (#11757, #14300, #13553). En la página oficial de J&T no hay WhatsApp. Lo que sí hay es el chat «J&T chat» en jtexpress.mx, de 9:00 a 20:00. **A la clienta se le da el chat de jtexpress.mx con su guía JMX, nunca un número sacado de un directorio de internet.** Antes de dar un canal de una paquetería, se comprueba en su página oficial.

- **7-dic (Karla con Claude, chat exportado de WhatsApp):** Jie ya había contestado en el grupo y en 2 Excel («tracking number.xls» del 2 y el 5-dic) **26 gestiones** que en el motor seguían como pendientes. La rutina las mostraba como «esperan a Jie» y armaba textos de «ya pedimos la guía» para clientas que **ya habían recibido** su paquete (12 conversaciones). **Cada vez que Jie manda un Excel o responde en el grupo, se cruza ese mismo día con las gestiones abiertas y se revisa cada guía en yuntrack** (en el PC de Karla yuntrack sí abre en el navegador de Claude). El chat se exporta desde el celular («Exportar chat» con archivos) y se guarda fuera de esta carpeta.

- **7-dic (rutina diaria):** el 4-dic se le escribió a #13901 como si fuera de España («Para España todavía no tenemos un plazo…»), pero el pedido es de Colombia y el cliente nos corrigió. **El país sale siempre de `ops_alegres_datos_envio.pais`**, nunca de la paquetería ni del formato del teléfono.

- **4-dic (Karla con Claude, respuestas de Jie):** dos correos prometieron cosas que Jie no reconoce.
  - **Cada AlbaMed trae su estuche y su cepillo dentro de la caja** (Jie, 4-dic; desde el 18-nov no van aparte y Jie devolvió lo cobrado de más). Si una clienta dice que solo le llegaron las férulas, **primero se le pide que revise dentro de cada caja**, antes de pedirle algo a Jie (#12871).
  - **El regalo de una promoción del anuncio («3 por el precio de 2») no aparece en el pedido de Shopify**, así que Jie despacha solo lo que dice el pedido (#13770). No falta nada por su lado: se le explica que es la promo y se le pide el envío. **Arreglo de raíz pendiente:** que la oferta de la tienda agregue la unidad de regalo al pedido, o corregir el anuncio.

- **2-dic (rutina diaria):** en el Sheet de Jie había 14 filas (191 a 204) con «Yes» que no tenían gestión en el motor: se pegaron en el Sheet sin registrarlas. Así el motor no sabe que el dato ya está hecho y la conversación queda abierta. **Cada fila que se pega en el Sheet se registra como gestión `enviado`** (la rutina deja las filas listas y las registra como `por_enviar`; cuando Karla las pega, pasan a `enviado`). Además, la página de J&T no acepta los 4 dígitos del teléfono mientras J&T no recibe el paquete: el correo lo explica antes de que la clienta lo intente.

- **2-dic (rutina diaria):** a las clientas que recibieron el 1-dic el enlace de J&T con la guía nueva, la página no les mostraba nada y volvieron a escribir («no hay respuesta», «sigo sin ver información», algunas pidiendo reembolso). J&T muestra el pedido recién cuando lo recibe en México; ese día las guías estaban despegando de China. **Cuando se manda el enlace de J&T con un pedido que todavía no llega a México, se le dice que los avances aparecen apenas J&T lo reciba, en unos días**, y se manda cuando ya despegó, no antes.

- **1-dic (Karla con Claude):** Jie también contesta con **un Excel** («tracking number.xls», columnas Order y tracking number) que Karla baja del WhatsApp. Se abre con Excel (en el PC de Karla no hay xlrd), se cruza con las gestiones `enviado` y cada guía se revisa en yuntrack antes de armar el correo. Así salieron 76 correos de guía nueva en un día. Si Jie manda 2 guías para un pedido, se usa la que se mueve.

- **30-nov (Karla con Claude):** en el Sheet de Jie («Alegres - Address changes for Jie», Drive de contacto@) la respuesta de Jie está en la columna **«Done? (Yes/No)»**, con Yes o No, y su comentario o la guía nueva en «Jie's comment». No dice «Done». Nada la lee sola: 42 cambios que Jie ya había marcado Yes (24 al 26-nov) seguían como pendientes en el motor. **Antes de decir que algo espera a Jie, se lee el Sheet** (el conector de Drive lo baja en CSV) y se pasa cada Yes a `jie_hecho` y cada No a `jie_no_puede` con su comentario.

- **30-nov (Karla con Claude):** las guías nuevas que manda Jie (reenvíos y cambios de etiqueta) no están en Shopify, porque Jie no las puede subir. El enlace de la tienda (`/apps/parcelpanel?nums=…`) dice «No se pudo encontrar la orden». Así salieron con un enlace roto #9896, #12788 y #13874 (26-nov). **Para una guía de Jie que no está en Shopify, se manda el enlace de J&T con la guía JMX** (`https://www.jtexpress.mx/trajectoryQuery?waybillNo=JMX…`, pide los últimos 4 dígitos del teléfono). La JMX sale en yuntrack.com con la guía YT. Además, cuando J&T cambia la etiqueta, la tienda le manda a la clienta un aviso falso de «entrega fallida» aunque el paquete siga en China: el 30-nov llegaron 5 reclamos por eso.

- **24-nov (del motor):** 40 clientas recibieron «pedimos que cambiara de dirección» y 39 solo habían completado un dato. La gestión se llama `cambio_direccion` en los dos casos, y el flujo se encendió sin mostrarle a Martin ejemplos reales. El nombre de una gestión no dice qué pidió la clienta: antes de encender se corre en seco, se leen los casos uno por uno y se muestran ejemplos, aunque el pedido venga de otra sesión.
- **24-nov:** en 7 de esos correos la guía nueva de Jie no era la que se estaba moviendo. Antes de mandar un enlace se revisa que esa guía tenga movimientos.

- **23-nov (Karla con Claude):** de 19 correos que estaban listos en la lista de Karla, 14 venían mal. Las fallas fueron:
  - la plantilla «¿dónde está mi pedido?» no traía disculpa, aunque se respondía 3 a 18 días tarde (regla 5);
  - daba fecha a quien no preguntó cuándo llega (regla 10);
  - un texto decía «ya está en México» con el paquete en el aeropuerto de China (`transito_nacional` se marca antes del vuelo);
  - las guías habían cambiado después de armar el texto;
  - 2 correos ya se habían mandado a mano;
  - en #13405 la clienta mandó su dirección y nunca se le pasó a Jie.

  **Antes de marcar «✔ Enviar», se revisa el hilo completo y el rastreo de hoy.**

- **24-nov (Karla con Claude):** se dio por hecho el cambio de #13643 porque Jie mandó una guía nueva, pero en el Sheet había marcado «No» (la dirección de envío y la de facturación no coincidían). **Una guía nueva no prueba que Jie hizo el cambio: la prueba es su «Done» en el Sheet o su respuesta con el número de pedido.** Antes de marcar ✅, mirar el Sheet de Jie.
- **19-nov:** la columna «✔ Enviar» quedó sin nombre al agregar columnas en Notion y el envío falló un día entero. Si un flujo dice «Could not find property», lo primero es revisar los nombres de las columnas.
- **19-nov:** la lista de Karla no tenía de dónde sacar correos, porque el filtro pedía «sale solo» y esos ya salían solos. Antes de dar por hecho que un flujo funciona, hay que contar cuántas cosas pasaron de verdad por él.
- **17-nov:** a un pedido se le escribió «Hola Alma» con el nombre del ejemplo del molde. El nombre siempre sale del pedido o de la firma de la clienta, nunca del ejemplo.
