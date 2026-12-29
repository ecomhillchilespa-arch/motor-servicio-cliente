# Pedido semanal de AlbaMed a Jie (decisión de Martin, nota de voz que Karla pegó el 22-dic)

**Qué decidió Martin**
- **No se piden 2.000 de una vez.** Jie compra con su plata y nosotros pagamos al despachar, por eso siempre carga lo mínimo. Se trata de que siga siendo así.
- **Cada jueves Karla proyecta la semana y le pide a Jie lo que se necesita**, mirando cómo vamos a estar «no el próximo lunes, sino el otro». Ahora mismo, lo necesario para ponerse al día.
- **Bolsas y manuales: sí** (punto 2 del mensaje de Karla).
- **Comprar stock nosotros es el peor de los casos.** Solo si Jie no cede, y Karla le muestra antes a Martin lo conversado.
- **Año Nuevo Chino:** ahí probablemente sí hay que poner algo. Karla calcula la fecha del pedido y negocia qué ofrecen (Lu, por ejemplo, ofreció personalizar casi sin invertir en stock).

**Cambia una regla anterior:** desde ahora Karla sí le propone cantidades a Jie, sin pedir permiso cada semana. Los pagos siguen siendo de Martin.

## La cuenta de cada jueves
**Pedir = vendidas sin salir + (venta por día × 18) − en la bodega de Jie − lo que ya viene en camino**

Los 18 días son 11 hasta que llega el pedido (el lunes subsiguiente) y 7 hasta que llega el de la semana siguiente. Con una venta de ~150 al día, cuando estemos al día serán unas **1.050 por semana**.

1. **Miércoles:** pedir a Jie el conteo y lo que viene en camino.
2. **Jueves:** Claude saca la venta y lo vendido sin salir, hace la cuenta y arma el mensaje.
3. **Lunes:** comprobar que llegó lo prometido.

```sql
select (select round(sum(i.cantidad)/7.0) from ordenes o join orden_items i using(store_id,order_number) where o.store_id='a7888bc0-222a-4b44-a330-62ed410077c1' and i.producto_titulo ilike 'AlbaMed%F%rula%' and o.fecha_orden::date between current_date-7 and current_date-1) venta_dia,
(select sum(i.cantidad) from ordenes o join orden_items i using(store_id,order_number) where o.store_id='a7888bc0-222a-4b44-a330-62ed410077c1' and i.producto_titulo ilike 'AlbaMed%F%rula%' and o.status_envio in ('pending','info_received') and o.fecha_orden::date>=current_date-21) sin_salir;
```

## Respuesta de Jie (WhatsApp privado con Karla, 22-dic en la noche)
- «There are currently **703 units in stock**; out of the 1,300 units, **500 are still pending arrival**.»
- «The 400 units from the December 17th order have arrived. The 500 units from the December 18th order will take another **4–5 days** to arrive.»
- «**I can fulfill a total order of 1,450 units, split into two separate batches**. I will also prepare the packaging bags and instruction manuals as soon as possible.»
- «I need to talk to Martin about preparations for the Spring Festival.»

**La cuenta con eso (23-dic, 9:40):** 148 al día y 1.240 vendidas sin salir. 703 + 500 + 1.450 = 2.653. Hasta el lunes 4-ene se necesitan ~3.016: **faltarían ~360**, o sobrarían ~140 si las 500 que faltan de las 1.300 son otras distintas de las 500 del 18-dic. Falta aclarar eso, las fechas de los dos lotes y cuántas bolsas y manuales encargó. Pasar el conteo de 703 al Sheet de stock.
## La cuenta del 25-dic (la del jueves 24 no se hizo)
- Conteo del 22-dic: 703 en bodega y ~1.240 vendidas sin salir. Desde entonces se vendieron 337 (~147 al día).
- Viene en camino: 500 (encargadas el 18-dic, entre el 26 y el 27) y 1.450 en dos lotes.
- 703 + 500 + 1.450 − 1.240 − 337 = ~1.076 libres, unos 7 días.
- **Para llegar al lunes 11-ene:** 147 × 18 = 2.646, menos 1.076 = **~1.550** (~1.050 si las 500 que faltaban de las 1.300 son otras distintas de las del 18-dic).
- Hoy quedan 851 vendidas sin salir: salieron unas 700 desde el 23-dic, así que las 703 ya deben estar casi usadas. **Falta el conteo nuevo para confirmar la cantidad.**

## La cuenta del 28-dic (lunes, de control)
- El último conteo sigue siendo el del 22-dic: 703 en bodega y ~1.240 vendidas sin salir. Desde entonces se vendieron 871 (~153 al día).
- Hoy hay 1.256 vendidas sin salir, casi todas del 20-dic en adelante.
- Con las 500 del 18-dic: 703 + 500 − 1.240 − 871 = **faltan ~900**. Con las 1.450 de los dos lotes sobrarían ~540, unos 3 días y medio.
- Falta que Jie diga si llegaron las 500 y las fechas de los dos lotes. El miércoles 30 se pide el conteo para la cuenta del jueves 31.

## La cuenta del 29-dic (martes, de control)
- El último conteo sigue siendo el del 22-dic: 703 en bodega y ~1.240 vendidas sin salir. Desde entonces se vendieron ~1.110 hasta ayer (160 al día en los últimos 7 días).
- Hoy hay 1.488 vendidas sin salir (el 28-dic eran 1.256).
- Con las 500 del 18-dic: **faltan ~1.150**.
- **Cambió lo que viene en camino (acuerdo de Martin con Jie, 28-dic):** de las 2.700 que Jie dijo que pediría para estas semanas encargó 1.000, y Martin le pidió las otras 1.700. Falta que Kevin confirme si las tiene y cuándo salen, y si las 1.450 de los dos lotes van dentro de esas 2.700.
- El miércoles 30 se pide el conteo para la cuenta del jueves 31.

## Conteo nuevo de Jie (respuesta del viernes 25-dic en la noche; Karla pasó la captura el 29-dic)
- «An additional 500 units will arrive tomorrow. We currently have **900 units in stock, with 857 units yet to be shipped**.»
- «Regarding the other 2,700 units, I need Martin's approval before placing the order. I have already raised the price due to an increase in shipping costs, but he has not yet responded.» **Quedó resuelto después:** el 28-dic Martin y Jie cerraron el pedido (encargó 1.000 y aceptó encargar las otras 1.700).
- **La cuenta corregida al 29-dic (reemplaza el «faltan ~1.150» de arriba):** 900 + 500 − 857 − ~690 vendidas desde esa noche = **faltan ~150**. Con las 1.000 encargadas quedan ~850 libres, unos 5 días. Falta que Jie confirme que llegaron las 500.
- **Ojo, casi no hay salidas desde el 26-dic:** ~100 férulas con primer movimiento entre el 26 y el 29-dic (del 22 al 25-dic fueron ~900), con 900 en bodega. Puede ser atraso del escaneo; se le pregunta a Jie.
## Situación del 22-dic
- Venta: ~151 al día (15 al 21-dic). Vendidas sin salir: ~1.270.
- En camino según Jie: 1.300 (a más tardar el 21-dic) y 500 (encargadas el 18-dic). Falta que confirme qué llegó y si las 400 del 17-dic iban dentro de las 1.300.
- Con eso quedan ~530 libres, unos 3 días y medio de venta. Un pedido de hoy llega entre el 30-dic y el 1-ene.
- **Para ponerse al día y llegar al lunes 4-ene faltan ~1.450** (~1.050 si las 400 iban aparte). Se puede partir en dos entregas.

## Bolsas y manuales
- El 15-dic quedaban 2.300, después de los pedidos de ese momento. Con las 500 del 18-dic y ~1.450 ahora, quedarían ~350. **Hay que encargarlas ya** (unos 10 días).
- De hoy al 23-feb (cuando vuelve a llegar mercadería después del Año Nuevo Chino) se necesitan ~8.900 férulas nuevas. **Faltarían unas 7.000 bolsas y manuales**, no 2.800 como decía la cuenta del 16-dic, que solo miraba el cierre. Referencia: en noviembre, 5.000 bolsas costaron USD 1.030 y 5.000 manuales USD 251.

## Año Nuevo Chino, AlbaMed
- Tienen que estar ~5.100 en la bodega de Jie el sábado 23-ene, además del pedido de cada semana.
- La fábrica hace de 3.000 a 5.000 por semana y en enero hay fila. Contando 2 semanas de producción, 3 días de envío y unos días de margen: **pedido confirmado a más tardar el lunes 4-ene**. Se empieza a conversar esta semana.