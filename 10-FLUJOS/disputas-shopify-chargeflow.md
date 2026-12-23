# Contracargos de tarjeta (Shopify Payments): cómo trabaja Chargeflow y cómo se vigila

*Martin, 15-dic: que el motor aprenda cómo es la app y cómo saber si está funcionando. Fuentes: el panel de la app (visto el 15-dic), la ayuda oficial de Chargeflow y de Shopify, y la tabla `pl_disputas_shopify`. Para PayPal, ver `disputas-paypal.md`.*

## Son 3 servicios distintos (cada uno puede fallar solo)
| Servicio | Qué hace solo | Cobra | Estado el 15-dic |
|---|---|---|---|
| **Automation** | Arma las pruebas y las carga en Shopify | 25 % de lo recuperado | ✅ Funciona |
| **Alerts** | Le devuelve la plata al cliente antes de que el reclamo sea contracargo | US$29 por alerta | ❌ No evita ninguno desde el 16-oct. El nombre de cobro de la tienda sale «In Progress» y otro «Disenrolled» |
| **Prevent** | Revisa cada pedido y pone la etiqueta «Proceed» o «Verify» | US$0,10 por pedido | ✅ Funciona y cobra |

- **Panel:** Shopify → Apps → Chargeflow (`app.chargeflow.io`).
- **Solo cubre Alegres y Shopify Payments.** PayPal no está conectado. Cada tienda necesita su propia cuenta: Fresia no aparece en esta, así que **sus contracargos se tratan como manuales** hasta confirmar lo contrario.
- **«Verify»** es un pedido de más riesgo. La app no frena el envío si nadie le puso reglas.

## Cómo viaja una respuesta (esto confunde)
1. La app carga un PDF de pruebas en Shopify, unos días después de abierto el contracargo. En la app pasa de «Processing» a «Bank Review».
2. **Shopify lo guarda y lo manda al banco cuando vence el plazo.** Hasta ese momento se pueden agregar pruebas; después, no.
3. Por eso, en `pl_disputas_shopify`:
   - `evidencia_enviada` vacía **no** significa que no haya pruebas cargadas;
   - `evidencia_enviada` unas horas después de `evidencia_vence` es lo normal. Ya pasaba en agosto y septiembre.
   - Comprobado en #11759: la app cargó las pruebas el 26-nov, el PDF está en Shopify y la tabla la muestra sin enviar.

**Ojo:** si Shopify dice «no hay pruebas suficientes para impugnar» y nadie hace nada, lo **acepta** solo y se pierde.

## Qué queda a mano
- **Punto rojo en la app («Please provide additional evidence»):** pide más pruebas. Se suben en Disputes → el caso → Upload Evidence (menos de 5 MB), **al menos 5 días antes del plazo**.
- **Guía cambiada por J&T:** la app solo ve la guía de Shopify, que quedó muerta. En #12925 cargó las pruebas sin datos de envío. Hay que conseguir la guía nueva con Jie y subir la captura de la entrega. El arreglo de raíz es cargar la guía nueva en Shopify (issue #7).
- **Correos del cliente:** la app no los ve. Son la mejor prueba contra «no reconozco el cargo».

| Motivo | Qué sirve |
|---|---|
| Fraude | Correo donde el cliente habla del pedido como suyo, entrega en la dirección de la compra, seguridad del pago aprobada |
| No le llegó | Rastreo con «Entregado», fecha y ciudad, y dirección igual a la del pedido |
| No es lo que compró | Página del producto, correos y la solución que se le ofreció |

Las pruebas son capturas reales con fecha, nunca tablas nuestras.

## Antes de hacer cualquier devolución
Se busca el pedido en `pl_disputas_shopify` y en `disputas` (PayPal):
- **abierto o en revisión:** no se devuelve aparte, porque se paga dos veces. Se resuelve dentro del contracargo;
- **`prevented`:** Chargeflow ya le devolvió la plata, aunque Shopify no lo muestre como «Reembolsado»;
- **`lost`:** el banco ya le devolvió;
- **`accepted`:** se aceptó el contracargo y el banco le devuelve: no se devuelve en Shopify (visto en #11335, 23-dic);
- **no aparece:** se puede devolver.

## Vigilancia diaria (paso 6c de la rutina)
```sql
select order_number, estado, motivo, monto, moneda, abierta::date,
       evidencia_vence::date - current_date as dias_para_vencer, actualizado
from pl_disputas_shopify where estado = 'needs_response' order by evidencia_vence;
```
La tabla es de Finanzas: se lee, no se edita.

| Señal | Qué se hace |
|---|---|
| `actualizado` de hace más de 24 h | Falló la lectura. No se concluye nada y se avisa a Finanzas |
| Vence en 10 días o menos | Abrir el caso en la app. Si sigue en «Processing» o con punto rojo, pedir las pruebas ese día |
| Abierto hace más de 7 días y sigue en «Processing» en la app | Faltan pruebas o la app no lo está tomando («unmanaged», «Billing Inactive») |
| Es de Fresia | Va a mano |
| Motivo fraude y el cliente nos escribió alguna vez | Subir ese correo |

**Una vez por semana, mirar en la app:**
- **Alerts → Settings:** el nombre de cobro tiene que dejar de decir «In Progress». Mientras tanto, los contracargos no se están evitando.
- **Billing:** los 3 servicios en «Active», la tarjeta vigente y el uso lejos del tope mensual (el 15-dic, US$28 de US$500).
- **Correos de pagos rechazados:** si aparece «Chargeflow.io», avisar a Martin el mismo día. En octubre hubo 9 rechazos entre el 19 y el 29, y las alertas no volvieron a evitar ninguno.

**Si falla el pago:** la ayuda oficial dice que dejan de atender las disputas hasta que se pague toda la deuda.

## Qué no se sabe todavía
- Por qué Alerts no se reactivó. Lo tiene que responder Chargeflow en el ticket de Martin.
- Si Fresia tiene su propia cuenta de Chargeflow.
- Si conviene conectar PayPal.

## Límites
Claude no envía pruebas, no acepta contracargos, no reembolsa, no cambia planes ni pagos y no responde el ticket. Prepara y propone.
