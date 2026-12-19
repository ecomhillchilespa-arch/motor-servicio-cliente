# Memoria de redes (lo que Karla corrige al responder comentarios)

*Karla, 1-dic: «el propósito es dejar memoria en el motor y que llegue un punto en que pueda responder solo». Cada comentario que respondemos juntas queda aquí: qué preguntó, qué tipo es, qué respuesta se usó y qué corrigió Karla. Cuando un tipo lleve varias respuestas seguidas sin correcciones, se propone que salga solo (igual que la plantilla «¿dónde está mi pedido?» del correo).*

## Cómo se usa
0. **Antes de responder (Martin, 3-dic):** Claude muestra el estado del motor de redes, es decir, qué tipos tiene cubiertos, cuántas veces se usaron y con cuántas correcciones, y ofrece 3 ejemplos de lo que respondería para un tipo. Karla corrige, y lo aprobado se guarda como molde.
1. Karla pega el comentario (nombre, producto o anuncio, y el texto).
2. Claude ubica el tipo en `30-PROPUESTAS/2026-11-18-redes/06-respuestas-vigentes.md` (R01 a R16). Si no hay uno, usa una respuesta nueva de abajo o arma una.
3. Toda respuesta pasa `scripts/revisar_redes.py comentario|privado archivo` (máximo 420 caracteres, sin dos puntos dentro de una frase, una exclamación, un emoji, firma «Mariana»).
4. Si Karla corrige algo, se anota **en el momento** en «Correcciones de Karla», y si cambia una respuesta vigente, se cambia también en `06-respuestas-vigentes.md`.
5. Al final de cada tanda se anota en «Registro» cuántos comentarios de cada tipo hubo.

## Quién aprueba
- **Karla** aprueba las respuestas de venta, envío, uso y quejas de pedidos (desde el 30-nov decide la gestión de clientas).
- **Martin** aprueba las que tocan **salud** (enfermedades, operaciones, embarazo, medicamentos, respiración), lo **legal** y la **plata** (garantía, reembolsos en público).

## Cómo sonar como Mariana y no como robot (aprobado por Karla el 2-dic; vale para todo lo que se responda desde ahora)
Un usuario escribió en un anuncio: «cuando respondas no uses la IA, no queda cercano… la gente lo nota». Tiene razón en lo que se ve: el 2-dic se publicaron 6 respuestas **idénticas** en el mismo hilo, todas con «Hola,» sin nombre y con las mismas frases hechas.
1. **Nunca dos respuestas iguales en el mismo anuncio.** Cada molde tiene la idea fija, pero la frase cambia. Se arman 3 o 4 versiones y se van rotando.
2. **Siempre el nombre** de la persona («Hola Marco»). Si no se sabe, se saluda corto y natural («¡Hola!»), nunca «Hola,» solo.
3. **Retomar algo que la persona dijo** con sus palabras («¿lo pediste hace 3 semanas?», «qué mal que llegó rota»). Es lo que más se nota humano.
4. **Más corto en público:** 1 o 2 frases y el privado. Lo largo va al privado.
5. **Fuera las muletillas** que se repiten en todo: «con mucho gusto te cuento 😊», «qué gusto que te interese», «de verdad 🙏». Máximo una por respuesta, y no siempre la misma.
6. **Emoji solo a veces**, no en todas, y variado.
7. Hablar como Karla escribe en WhatsApp: simple, cálido, sin frases de manual.
8. A quien pregunta si es IA no se le miente: se agradece el consejo y se responde con algo concreto.

## Reglas que ya salieron de corregir comentarios
- Tiempo de entrega antes de comprar: «una vez que sale tu pedido te llega **de 5 a 15 días**» (R03, Martin 27-nov «unos 15 días»; Karla lo cambió a «de 5 a 15 días» el 3-dic). Sin fecha exacta.
- «Envío gratis» sin nombrar el país (Karla, 30-nov).
- Nunca prometer salud («te sirve», «cura», «100 % seguro»). Si preguntan por una condición, forma de uso y «consúltalo con tu médico o dentista».
- Dr. Harryi: es el laboratorio que fabrica VisionPure, misma fórmula. Si viene en inglés, se le dan las instrucciones en español por privado.
- No ocultar quejas ni preguntas de quien compró. Solo insultos y spam.
- Al que ya compró y no le llega, siempre por privado. **Desde el 2-dic (Karla): si el comentario trae el nombre, primero se busca el pedido por ese nombre** (en el motor o en Shopify), se revisa el rastreo de hoy (yuntrack) y se responde directo con el estado real y el enlace: J&T con la JMX si la guía es de Jie y no está en Shopify, o el de la tienda si está. Solo si no aparece se le pide el correo o el número de pedido. **3-dic (Karla): si el motor no lo encuentra, antes del privado de «no lo encuentro» se le avisa a Karla para que lo busque en Shopify por nombre.** Si la guía tuvo cambio de etiqueta y no hay guía nueva, se le dice que su pedido no está cancelado y se suma a la lista para Jie.
- Si alguien escribe varios comentarios seguidos («Pagué 2», «No me llegaron», «Me estafaron»), se responde **uno solo**, el más reciente, y un privado.
- Si compró otra persona («se la hicieron a mi esposa»), en el privado se pide el correo con el que compró esa persona.
- Cuando una clienta cuenta en público que ya le llegó, se le agradece con R10: es la mejor respuesta a los que dicen «estafa» en el mismo hilo.
- No se responden emojis sueltos (🤔) ni comentarios entre usuarios («Nos avisas si te funcionó»).

## Respuestas nuevas (usadas el 29 y 30-nov, falta aprobarlas)
| Tipo | Ejemplo usado | Aprueba |
|---|---|---|
| «¿Es solo para 60 noches / de por vida?» (AlbaMed) | «No es solo para 60 días. AlbaMed es una férula que usas todas las noches y está pensada para durar…» (Mia) | Karla |
| ¿Respiro con la boca abierta? (AlbaMed) | «Va sobre los dientes, como un protector bucal, y no tapa la boca, así que respiras como siempre… Si tienes alguna condición para respirar, consúltalo antes con tu médico» (Rosa) | **Martin** (salud) |
| Dientes chuecos, faltantes (AlbaMed) | «Cada boca es distinta y no queremos prometerte algo que no sabemos. Lo mejor es que se lo preguntes a tu dentista… La guía indica que no se use con dientes flojos ni con aparatos de ortodoncia» (Hugo) | **Martin** (salud) |
| No funciona, babea, incomoda (AlbaMed) | Público tipo R09 + privado: «¿hace cuántas noches la usas y en qué posición la tienes ajustada?… empezar con el ajuste más suave» (Gaspar) | Karla |
| ¿Cómo se ajusta / cómo se usa? (AlbaMed, ya compró) | Público corto + privado: «Se pone sobre los dientes… Empieza con la posición mínima… súbela una posición y espera dos o tres noches… si te aprieta, bájala una… lávala con agua fría o tibia y el cepillo» (Manuel, Mario, 3-dic) | Karla |
| «¿Quién avala este producto?» (VisionPure) | «Lo fabrica el laboratorio Dr. Harryi… fórmula completa y lo que cuentan quienes ya lo usan. Es un producto de cuidado diario, no un medicamento» (Mago, 3-dic) | Karla |
| Advierte de fraudes en otros sitios | «Nuestra única tienda es alegrestiendamexico.com…» (Pplu, 3-dic) | Karla |
| Caja Dr. Harryi en inglés (VisionPure) | Público R08 + privado con instrucciones en español y pedir número de pedido (Javier) | Karla |
| ¿Es real o estafa? Ya compró y no le piden dirección | Público R05 + privado pidiendo número de pedido (María Alejandra) | Karla |
| Ya le llegó y pregunta por la etiqueta | R08 + forma de uso (Clean) | Karla |
| Pedido viejo sin llegar, reenvío en curso | Público R04 + privado «ya pedimos que te envíen tus 3 AlbaMed… en cuanto tenga la guía te la mando» (Eduardo) | Karla |
| Pedido viejo, insulta («rateros»), reenvío con guía que todavía no despega | Público R04 «ya ubiqué tu pedido» + privado con el número de pedido y «tu reenvío ya tiene su guía; apenas despegue te mando el enlace». Cuando despega, correo y privado con el enlace de J&T (Luz, #10067, 14-dic) | Karla |
| Pendientes sin respuesta escrita todavía | tabique / desviación, tienda física, párpado o mácula, envíos a Baleares (Mallorca) | Martin (salud) / Karla (España) |

## Arreglos de raíz que salieron de redes
- **Pago en OXXO o en efectivo (dato para Martin, 16-dic):** en una semana lo pidieron Violeta Pérez («no tengo tarjeta, ¿dónde pago en efectivo?»), Francisco Javier Ibáñez («si se pudiera pagar en OXXO… muchas personas como yo») y Julio (pago contra entrega, en correo), además de los R02 de siempre. A Francisco se le dijo que se le pasó al equipo. Decide Martin (es plata y pasarela de pago).
- **Caja Dr. Harryi (1-dic):** 4 comentarios en 2 días (Javier, Clean, Griselda, Ruth) dicen que no les llegó VisionPure, y en público parece que mandamos otro producto. Propuesta: que cada caja Dr. Harryi lleve una tarjeta en español («es VisionPure, misma fórmula» + forma de uso) y que los lotes nuevos salgan con la etiqueta VisionPure. Como seguro tiene un cargo de Jie, **Karla decidió proponérsela primero a Martin** (1-dic). **Martin, 2-dic: «buen intento pero no sé si realmente ayude».** Queda descartado: se sigue respondiendo con R08.

## Correcciones de Karla
*(se agregan aquí, con fecha: qué cambió y por qué)*
- **1-dic:** aprobó sin cambios la respuesta nueva a «¿en cuánto tiempo se ve el resultado?» (VisionPure). Quedó como **R17** en `06-respuestas-vigentes.md`.
- **1-dic:** aprobó sin cambios **R18** («ya probé otro y no me funcionó», AlbaMed) y **R19** («¿tienda física o pago al recibir?»).
- **1-dic (revisor):** en redes no va «buenos días» ni la hora, aunque la persona salude así.
- **7-dic, «Solo te da un mes» (AlbaMed):** el comentario hablaba del plazo de la **garantía**, no de cuánto dura la férula. Karla: aclarar que ese mes es la garantía y que la férula dura mucho más. Se nombra la garantía solo para deshacer la confusión, sin explicar condiciones ni devoluciones (eso sigue siendo de Martin). Cuando alguien diga «un mes» o «30 días», preguntarse primero si habla de la garantía.
- **7-dic, «es muy doloroso, muy grueso, no se amolda» (anuncio QuietLab):** Karla no lo dejó esperando a Martin. Público corto y por privado: «nuestra férula es delgada», pedir **foto de la férula y número de pedido**. Si alguien describe una férula gruesa o distinta, primero la foto: puede no ser nuestro producto (como Rico Flores el 2-dic).
- **15-dic, «el video es muy largo» (AlbaMed):** Karla lo aprobó como molde R20 (darle la razón y resumir en una línea, con el enlace). Ya van 3 quejas así («Tiempo perdido en todo el video», «háganlo de 30 seg», «qué pesado la de vueltas»): es un dato para Creativos sobre el anuncio de AlbaMed.
- **14-dic, «¿cómo saber que es original?» (VisionPure):** Karla aprobó agregar al R05 la línea «VisionPure puede llegarte con la etiqueta del laboratorio que lo fabrica, Dr. Harryi: es el mismo producto, con la misma fórmula». En el anuncio de VisionPure va siempre en el R05, para adelantarse a quien piensa que es falso cuando le llega así.
- **7-dic, Invisalign:** «¿se pone encima de mis férulas de Invisalign?» es ortodoncia → R07 «no es para ti», nombrando solo los alineadores.
- **7-dic, forma de trabajar:** a Karla le cuesta leer el lote completo de Notion en el chat («así es muy complicado»). Ella pega los comentarios desde Meta uno por uno, se responde cada uno y al final se archivan en Notion solo los que respondió.
- **3-dic (calibrando «precio / información»):** «más empático pero con mejores palabras». Los textos cortos y secos («te dejo aquí el precio…») le sonaron fríos. Lo que va: agradecer el interés («gracias por tu interés en…»), un detalle concreto del producto (AlbaMed «se adapta a tu boca, con 25 niveles de ajuste»), «sin costo de envío» en vez de «envío gratis» suelto, y cerrar ofreciendo acompañar («con gusto te acompaño en tu compra»). Sin volver a las muletillas repetidas.

## Registro
| Fecha | Comentarios | Tipos | Correcciones |
|---|---|---|---|
| 29 y 30-nov | ~17 | precio, ubicación, uso, Dr. Harryi, no llega, no funciona, salud | 0 registradas (antes de existir esta memoria) |
| 1-dic | 3 (VisionPure) | R02 pago contra entrega · R10 positivo · R17 tiempo de resultados (nueva) | 0 · R02 y R10 sin cambios |
| 1-dic | 4 (VisionPure) | R06 salud (carnosidad) · R08 Dr. Harryi · R09 no le funcionó (público + privado) · R02 pagar al recibir | 0 (Karla siguió sin cambios) |
| 1-dic | 3 (VisionPure) + 1 oculto | R05 ¿quién ya lo probó? · R16 etiqueta a otra persona · R01 precio | 0 |
| 1-dic | 3 (AlbaMed) | R18 ya probé otro (nueva) · R05 experiencias · R19 tienda física (nueva) | 0 · las 2 nuevas aprobadas sin cambios |
| 1-dic | ~10 (hilo del anuncio AlbaMed de Revista Alquimia) | R05 · R10 (Isra, ya le llegó) · R04 no llega, público + privado (Marco por su esposa, Antoni, Ayde, Aby) · sin respuesta: emojis y comentarios entre usuarios | 0 |
| 1-dic | 4 | R01 precio AlbaMed · R05 ¿cómo sé que llega? · R14 cuántas veces al día · R08 Dr. Harryi | 0 |
| 2-dic | 25 (lote desde Notion) | R04 no llega · férula rota · R05 · R02 · R08 · R06 · R11 · R12 · 4 archivados sin respuesta | 0 · después llegó el comentario «se nota que es IA» → reglas para sonar humana |
| 2-dic | 20 (uno a uno desde Meta, ya con las reglas nuevas) | quejas de no llega buscadas por nombre (#14485, #13625, #13581, #12929, #14293, #12592, #14952) · bruxismo R07b · saliva · Amazon/ML · precio · botón de comprar no funciona | 0 · Karla: buscar por nombre antes de pedir el correo |
| 3-dic | ~22 (VisionPure y AlbaMed) | precio · salud (cataratas, R06 sin mandar al médico: el revisor no lo deja) · saliva · cómo se ajusta (nueva) · pago al recibir · Dr. Harryi ×4 en un solo anuncio (Rodolfo, Jorge #13583, Carlos #7199) · ¿quién avala? (nueva) · brackets (R07) · no llega buscados por nombre: Sergio #11117 (devuelto a la bodega de CDMX, se le pidió la dirección), Arthur #13127 (relabel sin guía → a Jie) · Marco Delgado y Ana León sin pedido (se pidió el correo) · 3 etiquetas y 1 «Orales» sin respuesta | 0 · Karla aclaró que Rodolfo era Dr. Harryi |
| 2-dic (tarde) | privados y cierre | Gloria #14878 (otro correo) · Rossy (tienda física) · Marco por su esposa #13282 (relabel sin guía nueva → a Jie) · Rico Flores, foto de una férula de una pieza que no es AlbaMed (probable #10479; foto y pregunta mandadas a Jie) · al terminar se archivaron las 80 filas de redes abiertas en Notion | 0 · Karla: mandar la foto a Jie con el número de pedido |
| 6-dic (rutina) | 11 abiertos en Notion | 5 con molde (R05 ×2, R01 AlbaMed, R09 corto, R12) · 3 propuestas (2 no llega sin nombre, 1 Dr. Harryi enojado) · 1 DECIDE MARTIN (QuietLab «muy doloroso») · 2 archivados solos (emojis, «gracias») | pendiente de Karla |
| 4-dic | uno a uno, a mano (Karla: «haremos las respuestas de redes manual») | positivo (María Inés) · Dr. Harryi (Jorge Alberto Concha, sin pedido actual: va el molde igual) · no llega buscados por nombre: Fernando #13990 (en el aeropuerto, guía JMX por privado), Axur Lorank (no aparece: R03 «de 5 a 15 días» con disculpa) y Julio César Bautista (no aparece: se pidió pedido o correo) · al terminar se archivaron las 35 filas de redes abiertas en Notion | 0 |
| 15-dic | ~22 pegados por Karla uno a uno | molde nuevo R20 «el video es muy largo» (aprobado) · no llega, buscados por nombre: Felix Elizalde #15817 (en el aeropuerto; ocultar la foto del comprobante), Oswaldo #12278 (J&T dice entregado el 22-nov: privado pide dirección y foto para el reclamo), Amauri #2722 (pedido de mayo sin guía en el motor: Karla revisa Shopify) · sin pedido en el motor: Alejandra Fernández Cuervo y Juan Luis Chávez Aguirre (Karla busca en Shopify) · Dr. Harryi + «estoy peor» (Griselda, sin pedido: privado pregunta cómo lo aplica; si hay daño, a Martin) · R02 ×4, R01 ×2, R11, R14 (Felix Ruva + guía) · nuevas: «¿es suscripción?» (Blanca; confirmar en Shopify que no hay suscripción), «¿cuál es la correcta?» (venía de otra marca, sin promesa) · Fernando se suma a los que esperan el ajuste · 2 etiquetas sin respuesta · se archivaron 21 filas | 1 (R20) |
| 14-dic | ~30 pegados por Karla uno a uno | no llega, buscados por nombre: Luz #10067 (reenvío aún en China), Luis Solis #15241 (ya en México), Sonia #15972, Gustavo #14949 (Colombia), Argentina #12029 (J&T nunca lo escaneó: reenvío recomendado), Concepción #12617 (devuelto, nunca se le pidieron los datos: falla nuestra) · Dr. Harryi · pago al recibir R02 ×2 · R05 ×5 (nueva línea Dr. Harryi en VisionPure) · R01 ×3 · R10 Margarita · R11 · nuevas: «¿es desechable / 30 noches?» (3 casos, propuesta de molde; el título del producto dice «Garantía 30 noches»), «¿se respira por la boca?», «¿por qué no se ven los comentarios?», «¿cómo se adapta a cada dentadura?» · esperan a Jie el mecanismo de ajuste: José Francisco #7479 (fila abierta) y Tibiri · se archivaron 27 filas | 2 (R05 con Dr. Harryi; corrección «30 noches» = garantía) |
| 7-dic | 10 pegados por Karla uno a uno | R19 ubicación (UY) · garantía de un mes (nueva) · R05 compra segura · R01 me interesa · no llega buscado por nombre: Marko #13568 (relabel sin guía → a Jie) · Dr. Harryi (Alberto, probable #11916) · «muy doloroso» (foto y pedido) · Invisalign R07 · R05 ¿qué opinan? · se archivaron 9 filas; quedaron abiertas «¿cuánto dura?» y «Basura…» porque no se pegaron | 2 (garantía, pedir foto) |
| 16-dic | 13 pegados por Karla uno a uno (2 repetidos) | R01 ×2 (Wangpai, página de negocio: «¡Hola!» sin nombre; Ange) · R10 Sandris (sin repetir «veo mejor») · R01b Amelia · R05 Moreno Luis (2 versiones por producto) · R02 efectivo Violeta (no hay efectivo ni OXXO) · no llega, buscados por nombre: Araceli #15191 (hoy en reparto) y #15982 (2 compras de VisionPure en 8 días), Alexander #15516 (Colombia, ya en GMTC), Martina Martínez (no aparece: Karla busca en Shopify) · nueva: «¿por qué hay que comprar muchas?» (Veronica; propuesta R21, la oferta dice «60 noches sin roncar») · salud: ardor de ojos con VisionPure (Octavio, sin pedido: dejar de usar y al médico; a Martin) · R07 retenedores (Pedro) · Fernando Gil Vargas sigue esperando el ajuste | 0 |
| 17 y 18-dic | 14 pegados por Karla | no llega, buscados por nombre: Milagros Sevilla (no aparece), M Guadalupe López Trejo (¿#15926?, por confirmar) · cobros: Rosa Sarmiento #12453 y #13595, dice que le cobraron 3 veces (revisar si tiene suscripción) · «¿es desechable / cuántas noches dura?» ×2 (Luis Alda, Emilio Mejía): propuesta R21, espera el OK de Karla · R02 ×2 (OXXO, pago al recibir) · R10 ×2 · R01 · R01b · R19 · se archivaron las 25 filas respondidas el 16, 17 y 18-dic; las otras 223 abiertas desde el 9-dic se archivaron el 18-dic porque Karla confirmó que ya estaban respondidas en Meta (no se comprobó una por una). Entre ellas hay avisos de salud que Martin debe saber: infección en el ojo (10, 14 y 16-dic), ardor de ojos (15-dic) y dolor de mandíbula por 2 meses (12-dic) | 0 |
| 19-dic (rutina) | 31 abiertos en Notion (18 y 19-dic) | 14 con molde (información y precio ×5, ¿es confiable? ×3, cómo comprar, cómo se ajusta, pago al recibir, cómo se paga, positivo, no me funcionó) · 8 propuestas (frasco aplastado sin respuesta, no llegó, Dr. Harryi de Raúl = #10422 y #12457, «envío gratis» confundido con pago al recibir, «búsquenla en otra página» y «¿30 noches y se desecha?» ×3) · 4 DECIDE MARTIN (oclusiones, sin dientes, CPAP, apnea) · 4 para archivar sin responder · 1 etiqueta archivada | pendiente de Karla. **«¿30 noches y se desecha?» ya suma 8 casos: 3 versiones listas para el molde R21** |
