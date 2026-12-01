# Cómo se toca n8n (Karla y Martin, desde el 30-nov)

Martin decidió el 30-nov que **Karla arme y arregle ella misma los flujos de n8n del servicio al cliente**, con su Claude, para que vaya aprendiendo («la idea es que ella vaya entrenando y haciendo ese n8n, ya enseñé mi forma de trabajar, que siga eso»). Entra al mismo n8n que usa Martin. Su Claude se conecta a n8n y a Supabase como la sesión de Martin.

Esta es esa forma de trabajar. La sesión de Claude que toque n8n la sigue paso a paso, sea de Karla o de Martin.

## Qué se toca y qué no
- **Sí:** los flujos del servicio al cliente. Son los de `SISTEMA.md`: WF-R1, WF-R2, K1, K2, K3, M1, el rastreo (WF-C3), la rama «Para Karla» del flujo de cobros y los que empiezan con «SAC».
- **No, aunque se vean:** los flujos de finanzas, de las otras tiendas, de Creativos, de Media buying y de la caja. Si un arreglo necesita tocar uno de esos, se abre un issue `para-martin`.
- **No se crean ni se cambian credenciales** (las conexiones con Shopify, Gmail, Supabase, Notion o Slack). Una credencial nueva o con más permisos es un acceso, y los accesos los decide Martin.
- **La plata, la salud y lo legal siguen siendo de Martin.** Un flujo que devuelve plata, que responde sobre salud o que cambia una promesa legal no se enciende sin su OK directo.

## Cómo se hace un cambio (siempre igual)
1. **Entender antes de tocar.** Leer en `SISTEMA.md` qué hace el flujo y qué depende de él. Contar con datos cuántos casos pasan hoy y cuántos salen mal.
2. **Buscar la raíz.** Preguntar por qué pasa. El arreglo va a la causa, no al síntoma.
3. **Cambio chico.** Se toca el nodo que hace falta, no se rehace el flujo entero. Antes de guardar, se valida el flujo.
4. **Si cambia lo que le llega a una clienta**, se corre en seco sobre casos reales y se leen los ejemplos uno por uno. Se enciende con el interruptor apagado. El OK a la versión final lo da Karla si es gestión, o Martin si es plata, salud o legal. El nombre de una gestión no dice qué pidió la clienta (error del 24-nov).
5. **Probar** con una ejecución de prueba antes de publicar.
6. **Contar el primer día.** Después de publicar se mira cuántas cosas pasaron de verdad por el flujo y si salieron bien (error del 19-nov).
7. **Anotar.** Se anota en `SISTEMA.md` qué cambió, en qué flujo y por qué, y se hace commit y push con un mensaje simple.
8. **Si algo se rompe**, se vuelve a la versión anterior del flujo desde el historial de versiones de n8n, se anota y se avisa en el parte.

## Qué cambió en el buzón
- Los arreglos de n8n y los flujos de gestión **los aplica Karla con su Claude**. Ya no hace falta abrir un issue «Decidido por Karla:».
- El buzón `para-martin` queda para la plata, la salud, lo legal y los permisos o accesos (incluye pedir una credencial nueva o un permiso más). También para los flujos que no son del servicio al cliente.

## Revisión
En la reunión del viernes, la sesión de Martin lee lo que cambió en `SISTEMA.md` durante la semana y le cuenta a Martin en pocas líneas qué armó Karla. No es para aprobar: es para que él sepa.

Además, cada versión que se guarda de un flujo del servicio al cliente y cada cambio en Supabase queda anotado solo en la «🔎 Bitácora de cambios del motor SAC» de Notion (cada hora). Si los correos aprobados dejan de salir o un flujo de Alegres falla seguido, le llega una alarma a Martin por Slack. Eso no reemplaza el paso 7: igual se anota en `SISTEMA.md` qué cambió y por qué.
