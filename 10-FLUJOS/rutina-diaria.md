# Rutina diaria de correos (Karla, desde el 1-dic)

*Karla, 1-dic: «quisiera llevarlo todo en Notion, crear las respuestas predeterminadas y aprobarlas para enviar, para crear la memoria del motor y no perder el hilo: tener todo en un solo lugar».*

**Modo: REAL** (desde el 2-dic, Karla: «pásala a real»). Se cargan los textos en `sac_respuestas` (K3 los sube a Notion), se cierran las conversaciones que no necesitan respuesta y se ponen al día las gestiones con Jie. Nunca se envía nada: todo sale con el «✔ Enviar» de Karla.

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
   - **Espera a Jie:** tiene gestión abierta (`por_enviar`, `enviado`, `esperando_dato`) o la guía cambió de etiqueta («Change tracking number and relabel») y no hay guía nueva que se mueva. No va a Notion como correo; va en el reporte con el mensaje para Jie listo.
   - **Con molde:** se arma el texto (ver «Moldes») y se deja en `texto_para_karla` + `para_karla_nota` + `para_karla_at` + `mensaje_id` (= último mensaje de la clienta). K3 lo sube a Notion a la media hora.
   - **Uno por uno** (producto equivocado, vencido, cancelación, reembolso, salud, legal, sin número de pedido): se arma igual una **propuesta de texto** y la nota empieza con «DECIDE KARLA:» (o «DECIDE MARTIN:» si es salud, legal o plata fuera de `soluciones.md`), con la historia en 2 líneas y la opción recomendada. Nunca se nombra un reembolso como hecho.
6. **Todo texto pasa** `scripts/revisar_borrador.py borrador.txt mensaje_clienta.txt` (con `PYTHONUTF8=1`, archivos sin BOM). Con ERROR no se carga.
7. **Reporte para Karla** en el chat de la tarea: cuántos se cerraron, cuántos quedaron en Notion (con molde y para decidir), cuántos esperan a Jie, el mensaje para Jie listo para copiar y lo aprendido en el paso 1.
8. Anotar en `EN-QUE-ESTAMOS.md` una línea con el resumen del día, commit y `git push`.

## Moldes (los aprobados; el ejemplo manda)
- «¿Dónde está?»: `voz.md` + `20-CASOS/2026-11-24-orden-eliminada-guia-nueva.md` (guía nueva / cambio de etiqueta).
- J&T salió a entregar o no encontró a la clienta: `20-CASOS/2026-11-17-datos-faltantes-y-rescate-jt.md` (B), con WhatsApp 55 7100 1047 y la JMX.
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
