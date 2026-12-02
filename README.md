# Implementación de Odoo 20 para una empresa de remediación ambiental

![Portada](recursos/portada.png)

Este es un caso práctico de consultoría funcional en Odoo. Tomé una empresa parecida a una en la que trabajé, levanté sus procesos, configuré Odoo 20 Enterprise con la localización mexicana, cargué los datos y probé la operación completa: compra, producción, venta, facturación electrónica y cierre contable.

La empresa, sus clientes, proveedores y cifras son ficticios. Todo se hizo en una base de prueba de Odoo Online en diciembre de 2026, y el RFC EKU9003173C9 es el de pruebas que publica el SAT.

## La empresa

Biosuelo Norte tiene 35 empleados en Chihuahua. Hace proyectos de remediación de suelos contaminados con hidrocarburos y fabrica dos productos que también vende por separado: un biorremediador en saco de 25 kg (BN-25) y un cordón absorbente de 3 m (BN-CA). Llevaba su operación en CONTPAQi y Excel.

Lo que necesitaba resolver:

- No sabía cuánto le cuesta fabricar cada producto.
- No podía rastrear qué lote de materia prima llevaba cada saco.
- Los anticipos de los proyectos se registraban como venta.
- No conocía el margen de cada proyecto.
- Las compras grandes no pasaban por ninguna autorización.
- Los asientos de inventario se capturaban a mano al cierre de mes.

## Cómo quedó en Odoo

| Pantalla | Qué se ve |
| --- | --- |
| ![Compra](evidencia/04-compra-recibido-y-facturado.png) | **1. Compra.** La orden, lo recibido y lo facturado por el proveedor coinciden al 100%. |
| ![Recepción con lote](evidencia/01-recepcion-consorcio-lote-CB-2612-01.png) | **2. Recepción.** Cada entrada de materia prima se registra con su número de lote. |
| ![Producción](evidencia/07-orden-produccion-bn25.png) | **3. Producción.** Odoo descuenta la materia prima y calcula el costo real del saco: $564.50. |
| ![Trazabilidad](evidencia/08-trazabilidad-lote-bn25.png) | **4. Trazabilidad.** Desde el lote del producto terminado se ven los lotes de materia prima que lleva. |
| ![Anticipo](evidencia/11-factura-anticipo.png) | **5. Anticipo.** El 30% del proyecto minero ($271,962) se factura al confirmar el pedido y queda en la cuenta de anticipos, no en ventas. |
| ![Entrega parcial](evidencia/13-pedido-pendiente-backorder.png) | **6. Entrega parcial.** Lo que no hay en almacén queda pendiente sin detener lo que sí se puede entregar. |
| ![Factura](evidencia/15-factura-con-costo-de-venta.png) | **7. Factura.** El mismo asiento registra la venta, el IVA y el costo de lo vendido. El CFDI 4.0 se timbró en el ambiente de pruebas del PAC. |
| ![Balanza](evidencia/18-balanza-despues-del-cierre.png) | **8. Cierre.** Después del cierre de inventario, el inventario y la contabilidad coinciden: diferencia de $0. |

## Resultados

| Indicador | Resultado |
| --- | --- |
| Compras | 4 órdenes por $92,250 + IVA, recibidas con lote y facturadas |
| Costo real BN-25 | $564.50 por saco; se vende en $1,450 (margen de 61%) |
| Costo real BN-CA | $179.40 por pieza; se vende en $520 (margen de 66%) |
| Anticipo de proyecto | $271,962, el 30% de un pedido de $906,540 |
| Inventario contra contabilidad | $0 de diferencia después del cierre |
| CFDI 4.0 de prueba | UUID 61FF17BE-F343-455F-9FA4-E68743D209B1 ([XML](evidencia/20-cfdi-prueba-INV-2026-00002.xml)) |
| Pruebas | 11 casos: 8 aprobados, 2 con observación y 1 fallido, con su causa y solución |

Módulos usados: Contabilidad, Inventario, Compras, Fabricación y Ventas. Nómina, CRM y el timbrado real quedaron fuera.

## Documentación

| Documento | Qué contiene |
| --- | --- |
| [01 Levantamiento](docs/01-levantamiento-y-fit-gap.md) | Cómo trabaja hoy la empresa, qué necesita y qué cubre Odoo sin programar (14 requerimientos) |
| [02 Plan de solución](docs/02-plan-maestro-de-solucion.md) | Cómo configuré cada módulo y por qué |
| [03 Migración de datos](docs/03-migracion-de-datos.md) | Qué datos se pasan de CONTPAQi y Excel, en qué orden y cómo se cuadran |
| [04 Pruebas](docs/04-scripts-uat.md) | Los 11 casos que probé, con el resultado de cada uno |
| [05 Capacitación](docs/05-plan-de-capacitacion.md) | Sesiones por puesto y cómo acompañar el cambio |
| [06 Soporte](docs/06-soporte-y-mejora-continua.md) | Problemas que encontré, su causa, cómo se resolvieron y qué falta antes de arrancar |
| [07 Personalizaciones](docs/07-personalizaciones.md) | Tres peticiones de desarrollo y si convenía hacerlas |

Los catálogos que cargué están en [`datos/`](datos/) y las 19 capturas con el XML timbrado en [`evidencia/`](evidencia/).

## Autor

Carlos Daniel Torres Pillado, analista de datos con formación en estadística aplicada. Chihuahua, México.

- GitHub: [@cdtorrespi](https://github.com/cdtorrespi)
- Email: [cdtorres.pi@gmail.com](mailto:cdtorres.pi@gmail.com)
