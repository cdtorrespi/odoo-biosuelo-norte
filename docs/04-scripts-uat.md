# 04 · Scripts de pruebas de aceptación (UAT)

Se ejecutaron 11 pruebas de punta a punta el 2 de diciembre de 2026: 8 aprobadas, 2 aprobadas con observación y 1 fallida. La fallida no bloquea el arranque porque su causa es de configuración de usuarios.

## Resumen

| ID | Escenario | Resultado | Evidencia |
| --- | --- | --- | --- |
| UAT-01 | Recepción de materia prima con lote | Aprobada | 01, 02, 03 |
| UAT-02 | Factura de proveedor contra orden y recepción | Aprobada | 04, 05, 06 |
| UAT-03 | Aprobación de compra mayor a $50,000 | Fallida | Sin captura |
| UAT-04 | Orden de producción con consumo por lote | Con observación | 07 |
| UAT-05 | Trazabilidad del lote producido | Aprobada | 08 |
| UAT-06 | Pedido de servicio crea proyecto | Aprobada | 09 |
| UAT-07 | Factura de anticipo del 30% | Con observación | 10, 11 |
| UAT-08 | Entrega parcial sin existencia completa | Aprobada | 12, 13, 14 |
| UAT-09 | Factura de lo entregado con costo de venta | Aprobada | 15 |
| UAT-10 | Cierre de inventario y cuadre con contabilidad | Aprobada | 16, 17, 18 |
| UAT-11 | Timbrado de CFDI 4.0 en ambiente de pruebas | Aprobada | 19, 20 |

Los números de evidencia corresponden a los archivos de [`evidencia/`](../evidencia/).

## Detalle

### UAT-01 · Recepción de materia prima con lote
- **Precondición:** orden de compra P00004 confirmada (120 L de consorcio bacteriano).
- **Pasos:** abrir la recepción, capturar el lote CB-2612-01, ubicación Materia prima, validar.
- **Esperado:** existencia de 120 L en CUU/Stock/Materia prima con su lote.
- **Obtenido:** igual al esperado. Las 4 recepciones suman $92,250 en inventario.

### UAT-02 · Factura de proveedor contra orden y recepción
- **Precondición:** recepción validada.
- **Pasos:** crear factura desde la orden, capturar folio del proveedor y fecha, publicar.
- **Esperado:** coincidencia 100% con la orden; cargo a 115.02.01 e IVA pendiente de pago; abono a 201.01.01.
- **Obtenido:** igual al esperado. Factura BCA-0562 por $58,464.

### UAT-03 · Aprobación de compra mayor a $50,000
- **Precondición:** aprobación en dos niveles desde $50,000.
- **Pasos:** confirmar P00004 por $50,400.
- **Esperado:** la orden queda "Por aprobar".
- **Obtenido:** pasó directo a "Pedido de compra".
- **Causa:** el usuario de prueba es administrador de Compras, y Odoo aprueba automáticamente a ese rol.
- **Acción:** crear usuarios por rol (plan maestro) y repetir la prueba con un usuario "Comprador".

### UAT-04 · Orden de producción con consumo por lote
- **Pasos:** confirmar la orden de 40 sacos, generar lote, producir.
- **Esperado:** consumo de lotes de materia prima, lote BN25-2612-01, costo unitario de $564.50.
- **Obtenido:** costo correcto ($540.75 de materiales y $23.75 de mano de obra).
- **Observación:** el producto terminado entró a CUU/Stock y no a la ubicación Producto terminado, y las órdenes conservan el prefijo "WH" del almacén original. Se corrigen en el tipo de operación de fabricación.

### UAT-05 · Trazabilidad del lote producido
- **Pasos:** desde la orden terminada, abrir Trazabilidad.
- **Esperado:** el lote BN25-2612-01 muestra los lotes CB, DAP, UR y CA consumidos.
- **Obtenido:** igual al esperado.

### UAT-06 · Pedido de servicio crea proyecto
- **Pasos:** confirmar S00001 (Minera Valle de Plata, 350 t de remediación).
- **Esperado:** se crea un proyecto con cuenta analítica y una entrega para el producto.
- **Obtenido:** igual al esperado.

### UAT-07 · Factura de anticipo del 30%
- **Pasos:** Crear factura → Anticipo (porcentaje) → 30%.
- **Esperado:** factura por $271,962 a la cuenta 206.01.01, descripción "Anticipo del bien o servicio", ligada a la analítica del proyecto, una sola exhibición.
- **Obtenido:** cuenta, descripción y analítica correctas.
- **Observación:** la factura heredó el plazo del pedido (30% ahora, resto a 60 días) y se partió en dos vencimientos. Se cambió a pago inmediato. El campo de política de pago siguió en PPD y además quedó marcado "CFDI a público en general" porque el cliente no tiene RFC; ambos se corrigen antes de timbrar.

### UAT-08 · Entrega parcial sin existencia completa
- **Precondición:** pedido S00002 con 20 cordones (hay existencia) y 2 kits (sin existencia).
- **Pasos:** validar la entrega y elegir "Crear entrega parcial".
- **Esperado:** salen 20 cordones; queda pendiente CUU/OUT/00003 con los 2 kits.
- **Obtenido:** igual al esperado.

### UAT-09 · Factura de lo entregado con costo de venta
- **Pasos:** Crear factura normal desde S00002, publicar.
- **Esperado:** factura solo por los 20 cordones ($10,400 + IVA) y costo de venta de $3,588.
- **Obtenido:** igual al esperado; el mismo asiento registra venta, IVA trasladado no cobrado y costo de venta.

### UAT-10 · Cierre de inventario y cuadre con contabilidad
- **Precondición:** producciones terminadas, sin asiento de producción.
- **Pasos:** Contabilidad → Valoración de inventario → Generar asientos.
- **Esperado:** cuentas 115 iguales al valor del inventario.
- **Obtenido:** antes del cierre, producto terminado en −$3,588. Después: materia prima $68,332 y producto terminado $22,580 en contabilidad y en inventario. Diferencia $0.

### UAT-11 · Timbrado de CFDI 4.0 en ambiente de pruebas
- **Precondición:** certificado CSD de pruebas del SAT (RFC EKU9003173C9) cargado; PAC Solución Factible en ambiente de pruebas.
- **Pasos:** en la factura INV/2026/00002, Enviar → solo CFDI (sin correo) → Generar.
- **Esperado:** CFDI 4.0 firmado, con UUID y XML adjunto.
- **Obtenido:** estado "Signed", UUID 61FF17BE-F343-455F-9FA4-E68743D209B1. El XML trae subtotal $10,400, IVA $1,664, total $12,064, método PPD con forma de pago 99, clave de producto 47131907 y unidad H87.
- **Nota:** el receptor salió como RFC genérico XAXX010101000 porque el cliente no tiene RFC, y su nombre quedó como "GASOLINERA LAS MISIONES," (ver INC-08).
