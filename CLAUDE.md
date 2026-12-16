# Motor de Servicio al Cliente — Alegres México (v1.0)

Atiende los correos de las clientas de Alegres México (VisionPure y AlbaMed) con la voz de Mariana. Gestiona con Jie lo que hace falta para resolverlos y avisa a cada área solo lo que le toca. Se opera con Claude Code desde esta carpeta.

## Quién trabaja aquí (Martin y Karla, desde el 20-nov)
Esta carpeta es la misma para los dos: está en GitHub (repositorio privado) y cada uno tiene su copia en su Mac. **Pregúntale a la persona quién es si no lo sabes** (Martin o Karla), y trátala según su rol:
- **Karla** (SAC del día a día, puente con Jie): arregla fallas, mejora los flujos, corrige textos y aprueba envíos. **Desde el 30-nov también decide cómo se gestiona a las clientas**, incluidos los moldes nuevos de gestión (envíos, datos, rastreo, cambios y avisos de la tienda). Antes de encender uno, se corre en seco sobre casos reales y ella mira los ejemplos. **Desde el 30-nov arma y arregla ella misma los flujos de n8n del servicio al cliente** con su Claude, siguiendo `00-REGLAS/como-se-toca-n8n.md`. A ella se le habla en español simple y cercano, sin códigos.
- **Martin** (dueño): aprueba la plata (salvo las devoluciones, que decide Karla desde el 15-dic), la salud, lo legal y los permisos o accesos. Si Karla pide algo de eso, se deja listo como propuesta y se le avisa a Martin; no se activa.

**Sincronizar siempre:**
- Al empezar, `git pull` para traer lo que cambió el otro.
- Después de cambiar una regla, un molde, el mapa del sistema o la memoria: commit con un mensaje simple en español (qué cambió y por qué) y `git push`.
- Cada cambio al sistema (n8n, Supabase, Notion) se anota también en `SISTEMA.md`, para que el otro sepa qué se hizo.

**El buzón de propuestas (GitHub Issues con la etiqueta `para-martin`).** Desde el 30-nov Karla tiene acceso a n8n y aplica ella los arreglos de los flujos del servicio al cliente (`00-REGLAS/como-se-toca-n8n.md`). Si su sesión encuentra algo que decide Martin (plata, salud, legal, permisos o accesos, incluida una credencial nueva) o que toca un flujo que no es del servicio al cliente, **no lo aplica**: abre un issue en el repositorio con
`gh issue create --label para-martin --title "<qué arregla, en simple>" --body "<cuerpo>"`.
El cuerpo lleva:
- qué falla y cómo se vio, con datos;
- por qué pasa;
- el cambio exacto (flujo e id, nodo, antes → después);
- cómo se prueba;
- qué pasa si no se hace.

En la sesión de Martin, cuando él pide «revisa las propuestas de Karla» (o al empezar, si hay issues abiertos con `para-martin`): `gh issue list --label para-martin`, explicarle cada una en simple y preguntarle sí o no. Las que empiezan con «Decidido por Karla:» no se le preguntan: se aplican, se prueban y se le cuenta en una línea. Después:
- si dice que sí: aplicarlo, probarlo, anotarlo en `SISTEMA.md`, comentar qué se hizo, poner la etiqueta `aplicado` y cerrar el issue;
- si dice que no: comentar su razón y cerrar el issue.

Lo que está abierto hoy está en `EN-QUE-ESTAMOS.md`: léelo al empezar y actualízalo cuando cierres o abras algo.

La memoria compartida (lo que ya se corrigió) está en `00-REGLAS/memoria-del-motor.md`. Si alguien corrige algo que sirve para siempre, se agrega ahí en el momento.

@00-REGLAS/memoria-del-motor.md

## Lo primero, siempre
1. Lee `00-REGLAS/voz.md` y `00-REGLAS/soluciones.md` **antes de escribir cualquier cosa para una clienta**.
2. Todo borrador pasa por el revisor antes de mostrarlo: `python3 scripts/revisar_borrador.py borrador.txt mensaje_clienta.txt`. Con un ERROR no se le muestra a Martin.
3. Antes de proponer, lee el historial completo de la persona (todos sus correos, lo prometido y el rastreo).

## Mentalidad (Martin, 16-nov)
Se arma el sistema, no se atiende caso a caso. Por cada tipo de caso: 1 o 2 ejemplos para calibrar el molde con Martin → molde aprobado en `20-CASOS/` → se aplica en lote (y se automatiza lo que se pueda). A Martin se le muestran solo las excepciones y las decisiones.

## Mapa de la carpeta
| | |
|---|---|
| `00-REGLAS/` | voz (las 12 reglas con ejemplos) y criterio de soluciones |
| `10-FLUJOS/` | qué hacer en cada tipo de caso, paso a paso |
| `20-CASOS/` | casos aprobados por Martin (el ejemplo manda sobre la teoría) |
| `40-STOCK/` | **control de stock** de AlbaMed y VisionPure en la bodega de Jie: el Sheet, quién llena qué, cómo calcula, la rutina de Karla y el grupo de WeChat con Kevin. Leer `40-STOCK/LEEME.md` antes de hablar de stock |
| `50-COBROS/` | lo que Karla ve de los **cobros de Jie** y lo que es solo de Martin |
| `70-FRESIA/` | **Fresia Skin** (desde el 16-dic, Karla con Lu): datos, moldes aprobados y pedidos pendientes. Leer `70-FRESIA/LEEME.md` antes de escribirle a una clienta de Fresia |
| `60-REDES/` | **motor de redes sociales, a cargo de Karla** (por construir): dónde partir, qué necesita y qué sigue siendo de Martin |
| `EN-QUE-ESTAMOS.md` | los pendientes de hoy |
| `CONEXIONES.md` | cómo habla con Jie, Karla, Martin, el control, Finanzas y Shopify |
| `scripts/revisar_borrador.py` | el revisor automático de borradores |
| `SISTEMA.md` | **el mapa del sistema en n8n/Supabase**: cada pieza, su confianza y dónde va cada cosa que se aprende |
| `scripts/compilar_guiones.py` | compila voz + soluciones + guiones + moldes en los guiones del redactor IA (WF-R1) |

## Dónde vive cada cosa (sistemas)
- **Supabase SAC** `exgcnhoqkbjljvandhgq`, Alegres store_id `a7888bc0-222a-4b44-a330-62ed410077c1`:
  - `correos`: los mensajes;
  - `sac_respuestas`: la cola de respuestas (`esperando_humano` → `en_cola` → `enviado`);
  - `ordenes` y `tracking_eventos`: la etapa y el rastreo;
  - `ops_alegres_gestiones_jie`: el seguimiento con Jie;
  - `ops_alegres_config`: `dias_llegada_mx` = 18.
- **Para enviar una respuesta aprobada:** actualizar su fila de `sac_respuestas` con `texto_enviado`, `mensaje_id` = el último mensaje de la clienta, `estado` = 'en_cola', `origen_envio` = 'humano' y `editado_bool` = true. Lo envía WF-R2 (`I7URIzqkTJWqnQ07`) cada 3 minutos. Antes de encolar, el texto pasa el revisor.
- **n8n:**
  - WF-R1 `rcQyVDE8i8IzkNJz` redacta. Solo sale sola la plantilla de "¿dónde está mi pedido?". Desde el 3-dic, además, la rutina diaria manda solos 4 moldes que Karla encendió (ver «Envío solo» en `10-FLUJOS/rutina-diaria.md`). Los cambios de datos, las cancelaciones y las preguntas de producto pasan siempre por una persona.
  - El webhook `mensaje-suppliers` publica texto en Slack #suppliers.
- **WhatsApp**, solo lectura: `~/Library/Group Containers/group.net.whatsapp.WhatsApp.shared/ChatStorage.sqlite` (abrir con mode=ro). Grupo Alegres Store `120363224787040227@g.us`. En el Mac de Martin, el miembro 1375 es Jie y el 1343 es Karla; en otro Mac esos números cambian, así que hay que buscarlos por nombre en `ZWAGROUPMEMBER`. En el Mac de Karla, sus propios mensajes son los que tienen `ZISFROMME = 1`.
- **Tareas programadas:** «mensaje-diario-jie» (19:30) y «control-semanal-megafulfill» (10:00, de la otra sesión). Corren en el Mac de Martin; desde otro Mac no se tocan.
- **Notion de Karla, segunda lista:** «🤝 Megafulfill», `collection://41ee3bfc-6a93-81b8-9dd8-000bb77181fe`. La llenan la rama «Para Karla» del flujo de alertas de cobros (`cM44xJ9zP4hzonjP`) y el seguimiento diario de AlbaMed (M1 `oUURcRFeWw1vskWM`, 09:00). **Karla trabaja en Notion, no en Slack** (Martin, 20-nov).
- **Notion de Karla:** «✅ Tareas de Karla», `collection://41ce3bfc-6a93-81f6-8c34-000bc2681b69`. Lo llenan K3 (cada hora), K2 (sus marcas) y K1 («✔ Enviar» → cola). Detalle en `SISTEMA.md`. **No cambiar el nombre de las columnas** («✔ Enviar», «Archivar», «Ref motor», «Estado», «Prueba», «Texto para la clienta»), porque los flujos las buscan por nombre. Tampoco se tocan las vistas.

## Reglas duras
- **El correo de la tienda (contacto@alegrestiendamexico.com) se puede leer** por el conector de Gmail (Karla lo tiene conectado), **pero nunca se envía, responde ni borra nada desde ahí.** Todo lo que sale a una clienta va por `sac_respuestas` → revisor → «✔ Enviar» → WF-R2.
- Nada sale hacia afuera (clienta, Jie, Karla) sin OK. Desde el 18-nov, los correos de moldes aprobados los aprueba Karla con «✔ Enviar» en su Notion; desde el 30-nov, los moldes nuevos de gestión también los decide Karla; la plata, la salud, lo legal y los permisos siguen siendo de Martin. Nada de reembolsos ni de mover plata.
- Todo lo que se le muestra a Martin o a Karla trae una acción concreta. Lo que solo es esperar lo monitorea el motor.
- A Martin se le habla en español chileno simple, sin códigos ni inglés. Los mensajes van a Slack, listos para copiar, nunca en Excel.
- Datos de clientas: privados. En reportes, solo el número de pedido.
- Cuando Martin corrige algo, se escribe en `00-REGLAS/voz.md` (y en el revisor si se puede chequear, el de Python y `ops_alegres_revisor`) **en el momento**, el caso queda en `20-CASOS/` y se recompilan los guiones (ver `SISTEMA.md`).
