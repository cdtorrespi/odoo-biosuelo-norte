# 01 · Levantamiento y análisis Fit/Gap

De 14 requerimientos, 10 se cubren con Odoo estándar o con configuración, 2 con un ajuste de proceso y 2 con desarrollo menor. Ninguno impide el arranque.

## Cómo se levantó

Un taller de 2 a 3 horas por área (administración, compras, planta, ventas y campo), cada uno con su usuario clave. Preguntas guía:

- ¿Quién autoriza una compra y hasta qué monto?
- ¿Cómo se identifica un lote de consorcio bacteriano y cuánto dura?
- ¿Cuándo se factura un proyecto: al inicio, por avance o al terminar?
- ¿Cómo se calcula hoy el costo de un saco de biorremediador?
- ¿Dónde está el material que salió a una obra?

## Proceso actual (AS-IS)

```mermaid
flowchart LR
    A[Pedido por WhatsApp o correo] --> B[Excel de pedidos]
    B --> C[Compra sin autorización formal]
    C --> D[Entrada de almacén en Excel]
    D --> E[Producción sin registro de consumo]
    E --> F[Factura en CONTPAQi]
    F --> G[Captura contable manual]
    G --> H[Cierre en 15 días]
```

Cada paso se captura dos veces (Excel y CONTPAQi), el costo del producto se estima y el inventario solo se conoce con el conteo físico semestral.

## Proceso futuro (TO-BE)

El flujo completo en Odoo está en el [README](../README.md#flujo-implementado). Cada documento genera el siguiente y su asiento contable sin recaptura.

## Matriz Fit/Gap

| ID | Requerimiento | Clasificación | Solución | Esfuerzo |
| --- | --- | --- | --- | --- |
| RQ-01 | Facturar CFDI 4.0 con complemento de pagos | Fit | Localización mexicana estándar | 0 h |
| RQ-02 | Catálogo de cuentas con código agrupador SAT | Fit | Plan de cuentas MX | 0 h |
| RQ-03 | Costo real por lote fabricado | Configuración | Costo promedio, lista de materiales y costo por hora del centro de trabajo | 4 h |
| RQ-04 | Trazabilidad de lotes de proveedor a cliente | Configuración | Lotes en materias primas y producto terminado | 2 h |
| RQ-05 | Control de material enviado a obra | Configuración | Ubicación "Obras" | 3 h |
| RQ-06 | Aprobación de compras mayores a $50,000 | Configuración | Doble validación y rol "Usuario" para compradores | 2 h |
| RQ-07 | Facturar anticipos de proyectos | Configuración | Anticipo desde el pedido, cuenta 206.01.01, pago inmediato | 2 h |
| RQ-08 | Rentabilidad por proyecto | Configuración | Servicio que crea proyecto y contabilidad analítica | 3 h |
| RQ-09 | Retención a arrendador persona física | Configuración | IVA 16% y retención de IVA 10.67% en el producto | 1 h |
| RQ-10 | Entregas parciales cuando falta existencia | Fit | Pedido pendiente (backorder) estándar | 0 h |
| RQ-11 | Registrar merma de producción por turno | Ajuste de proceso | Desecho (scrap) en la orden de producción | 1 h |
| RQ-12 | Comisiones de vendedores | Ajuste de proceso | Reporte de ventas por vendedor; módulo en fase 2 | 2 h |
| RQ-13 | Registrar el manifiesto de residuos peligrosos de cada viaje | Desarrollo menor | Campos y reporte nuevos con Odoo Studio | 12 h |
| RQ-14 | Etiqueta de lote con el formato del cliente principal | Desarrollo menor | Reporte personalizado | 8 h |

**Criterio aplicado:** se prefiere el estándar y la configuración sobre el desarrollo, porque cada desarrollo cuesta en cada actualización de versión. Los dos desarrollos se evalúan en [07 · Personalizaciones](07-personalizaciones.md).
