# 02 · Plan maestro de solución

Este documento fija cómo funciona Biosuelo Norte en Odoo 20 y por qué. Cada decisión responde a un requerimiento de la [matriz Fit/Gap](01-levantamiento-y-fit-gap.md).

## Empresa y localización

| Parámetro | Valor | Motivo |
| --- | --- | --- |
| Régimen fiscal | 601 General de Ley Personas Morales | Sociedad anónima |
| Código postal de expedición | 31000 | El CFDI 4.0 lo exige al emisor |
| RFC | EKU9003173C9 (RFC de pruebas del SAT) | Base de práctica |
| PAC | Solución Factible, ambiente de pruebas | El que indica Odoo para pruebas sin credenciales |
| Tipo de cambio | Banxico, diario | Fuente oficial |
| IVA | Con base en flujo de efectivo | El IVA se acredita y se traslada al pagarse (LIVA) |

## Inventario y costeo

| Decisión | Justificación |
| --- | --- |
| Costo promedio ponderado | El precio de urea, composta y polipropileno cambia con cada compra |
| Valuación perpetua | Cada compra y cada venta generan su asiento; la producción se contabiliza con el cierre de inventario |
| Lotes en materias primas y producto terminado | El consorcio bacteriano es biológico: si un lote falla hay que saber a qué proyectos llegó |
| Una cuenta de inventario por categoría | Separa en la balanza materia prima, producto terminado e insumos |

| Categoría | Cuenta de inventario | Cuenta de costo |
| --- | --- | --- |
| Materia prima | 115.02.01 Materia prima | 501.01.01 Costo de venta |
| Producto terminado | 115.04.01 Productos terminados | 501.01.01 Costo de venta |
| Insumos de obra | 115.01.01 Inventario | 501.01.01 Costo de venta |
| Servicios ambientales | No aplica | 501.02.01 Costo de servicios |

**Almacén:** Planta Chihuahua (código CUU), con ubicaciones Materia prima, Producto terminado, Insumos de obra y Obras.

## Manufactura

Las listas de materiales se definen **por lote de producción**, como se fabrica en planta.

| Producto | Lote | Componentes | Operaciones |
| --- | --- | --- | --- |
| Biorremediador BN-25 | 40 sacos | 860 kg composta, 60 kg urea, 40 kg fosfato diamónico, 40 L consorcio bacteriano, 40 sacos | Mezclado e inoculación 90 min; ensacado 60 min (mezcladora, $380/h) |
| Cordón absorbente BN-CA | 20 piezas | 24 kg fibra de polipropileno, 64 m malla, 80 m cuerda | Llenado y cosido 300 min (línea de cordones, $260/h) |

**Costo resultante del primer lote (verificado en Odoo):**

| Producto | Materiales | Mano de obra | Costo unitario | Precio | Margen |
| --- | --- | --- | --- | --- | --- |
| BN-25 | $540.75 | $23.75 | $564.50 | $1,450 | 61% |
| BN-CA | $114.40 | $65.00 | $179.40 | $520 | 66% |

## Compras

- Aprobación en dos niveles para órdenes mayores a **$50,000**. Solo aplica a usuarios con rol "Usuario" en Compras; el administrador se aprueba solo (ver UAT-03).
- Cada materia prima tiene proveedor, precio y tiempo de entrega, para que Odoo proponga la compra.
- La factura de proveedor se crea desde la orden y se valida contra lo recibido.

## Ventas y proyectos

- El servicio de remediación (por tonelada) **crea un proyecto** al confirmarse el pedido; el proyecto lleva su cuenta analítica.
- Los anticipos se facturan desde el pedido a la cuenta **206.01.01 Anticipo de cliente nacional**, con la descripción del SAT "Anticipo del bien o servicio", y se cobran en una sola exhibición (PUE).
- Los productos se facturan **por cantidad entregada**; los servicios, por cantidad pedida.

## Impuestos y retenciones

| Caso | Impuestos |
| --- | --- |
| Ventas nacionales | IVA 16% |
| Renta de maquinaria a persona física | IVA 16% y retención de IVA 10.67% (dos terceras partes). No lleva retención de ISR del 10%, que aplica al arrendamiento de inmuebles |
| Servicios de laboratorio (persona moral) | IVA 16% |

## Roles propuestos

| Rol | Permisos |
| --- | --- |
| Comprador | Compras: Usuario (sus órdenes mayores a $50,000 esperan aprobación) |
| Gerente de administración | Compras: Administrador, Contabilidad: Contador |
| Almacenista | Inventario: Usuario |
| Jefe de planta | Fabricación: Usuario |
| Vendedor | Ventas: Usuario, solo sus documentos |
| Dirección | Lectura de tableros y reportes |
