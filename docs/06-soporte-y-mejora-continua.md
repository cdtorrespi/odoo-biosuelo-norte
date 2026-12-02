# 06 · Soporte y mejora continua

Durante las pruebas aparecieron 8 incidencias; 4 están resueltas y 4 quedan pendientes antes del arranque. Todas son de configuración o de datos, ninguna es un error de Odoo.

## Registro de incidencias

| ID | Síntoma | Causa raíz | Solución | Estado |
| --- | --- | --- | --- | --- |
| INC-01 | Órdenes de compra sin condiciones de pago | La carga por API no ejecuta el autollenado de la pantalla | Se asignó el plazo del proveedor; checklist de carga actualizado | Resuelta |
| INC-02 | Renta de maquinaria con retención de ISR del 10% | Impuesto mal asignado en el producto: esa retención es para arrendamiento de inmuebles | Se dejó IVA 16% y retención de IVA 10.67% | Resuelta |
| INC-03 | Factura de anticipo partida en dos vencimientos | La factura heredó el plazo del pedido | Plazo de pago inmediato en la factura de anticipo | Resuelta |
| INC-04 | Balanza con producto terminado en negativo | Producciones sin contabilizar: el cierre de inventario es manual | Cierre de inventario ejecutado; se agregó al calendario de cierre mensual | Resuelta |
| INC-05 | Compra mayor a $50,000 sin aprobación | El usuario de prueba es administrador | Definir roles por usuario (plan maestro) | Pendiente |
| INC-06 | Producto terminado en CUU/Stock y órdenes con prefijo "WH" | El tipo de operación de fabricación conserva los valores del almacén original | Cambiar ubicación destino y secuencia del tipo de operación | Pendiente |
| INC-07 | Facturas marcadas "CFDI a público en general" | Clientes sin RFC | Capturar RFC de clientes antes de timbrar | Pendiente |
| INC-08 | En el XML el receptor se llama "GASOLINERA LAS MISIONES," | Odoo quita "S.A. de C.V." del nombre capturado y deja la coma | Capturar la razón social como en la constancia del cliente, sin régimen societario ni coma | Pendiente |

## Mejoras propuestas

| Mejora | Beneficio | Esfuerzo |
| --- | --- | --- |
| Reglas de reabastecimiento para urea, composta y consorcio | Odoo propone la compra al llegar al mínimo; evita paros de planta | 2 h, estándar |
| Cierre de inventario diario en lugar de manual | La balanza refleja la producción todos los días | Configuración |
| Cuenta propia para la mano de obra absorbida por producción | Hoy se abona a 601.84.01 Otros gastos generales; una cuenta dedicada hace legible el estado de resultados | 1 h |
| Fecha de caducidad en el consorcio bacteriano | Alerta antes de usar un lote vencido | 1 h, estándar |

## Antes de un arranque real

1. Cargar el CSD real de la empresa y usar la razón social exacta de su constancia: el ambiente de pruebas aceptó "BIOSUELO NORTE" con el RFC de pruebas, pero en producción el nombre del emisor debe coincidir con la constancia de situación fiscal.
2. Capturar el RFC y la razón social sin régimen societario de clientes y proveedores (hoy vacíos por ser empresas ficticias).
3. Crear usuarios por rol para que la aprobación de compras aplique (ver UAT-03).
4. Enviar la producción terminada a la ubicación Producto terminado (INC-06).
5. Registrar los costos de obra (laboratorio, maquinaria) con la cuenta analítica del proyecto para medir su margen.

## Modelo de soporte después del arranque

| Etapa | Duración | Atención |
| --- | --- | --- |
| Acompañamiento intensivo | Semanas 1 a 4 | En sitio la primera semana; respuesta el mismo día |
| Estabilización | Meses 2 y 3 | Tickets con prioridad; revisión del primer cierre mensual |
| Mejora continua | Después del mes 3 | Revisión trimestral de procesos y propuestas como las de arriba |
