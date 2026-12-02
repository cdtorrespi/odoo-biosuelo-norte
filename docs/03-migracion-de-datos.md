# 03 · Migración de datos

Se migran catálogos maestros y saldos de apertura; el historial de movimientos se queda en CONTPAQi para consulta. La migración se valida con cuadres firmados por el cliente.

## Alcance

| Dato | Origen | Se migra | Registros en este caso |
| --- | --- | --- | --- |
| Productos y servicios | Excel de inventario y catálogo CONTPAQi | Sí | 18 |
| Clientes | CONTPAQi | Sí, solo activos | 5 |
| Proveedores | CONTPAQi | Sí, solo activos | 6 |
| Listas de materiales | Hoja de fórmulas de planta | Sí | 2 |
| Saldos contables de apertura | Balanza de CONTPAQi al cierre | Sí | Según corte |
| Inventario inicial | Conteo físico del día de corte | Sí, por lote | Según corte |
| Facturas abiertas (CxC y CxP) | CONTPAQi | Sí, una línea por documento | Según corte |
| Historial de facturas y pólizas | CONTPAQi | No | 0 |

## Mapeo de campos (ejemplo: productos)

| Campo en origen | Campo en Odoo | Regla |
| --- | --- | --- |
| Clave | Referencia interna | Prefijo por tipo: MP, PT, IN, SV, CS |
| Descripción | Nombre | Sin abreviaturas ni mayúsculas sostenidas |
| Línea | Categoría de producto | Mapeo a 4 categorías (ver plan maestro) |
| Unidad | Unidad de medida | Homologar "KGS", "Kilo", "kg" a **kg** |
| Clave SAT | Categoría UNSPSC | Validar contra el catálogo c_ClaveProdServ |
| Costo | Coste | Solo para productos sin existencia; el resto toma costo de la carga de inventario |
| Precio lista | Precio de venta | Sin cambio |
| Maneja lote (sí/no) | Método de seguimiento | "Por lotes" en materias primas y producto terminado |

Las plantillas con los datos cargados están en [`datos/`](../datos/).

## Reglas de limpieza

1. **Duplicados:** un cliente se considera duplicado si coincide el RFC; se conserva el de movimiento más reciente.
2. **RFC:** validar estructura (12 caracteres moral, 13 física) y contra la constancia de situación fiscal.
3. **Inactivos:** productos sin movimiento en 18 meses no se migran.
4. **Unidades:** una sola unidad por producto; las conversiones van en la unidad de compra.
5. **Códigos postales:** obligatorios para todo cliente que se facture (CFDI 4.0).

Herramientas en Excel: Power Query para unir y limpiar fuentes, BUSCARX para cruzar contra catálogos SAT y tablas dinámicas para los cuadres.

## Orden de carga

```mermaid
flowchart LR
    A[Catálogos SAT y categorías] --> B[Clientes y proveedores]
    B --> C[Productos]
    C --> D[Listas de materiales]
    D --> E[Saldos contables de apertura]
    E --> F[Inventario inicial por lote]
    F --> G[CxC y CxP abiertas]
```

Cada paso depende del anterior: un producto necesita su categoría, una lista de materiales necesita sus productos.

## Cuadres de validación

| Cuadre | Criterio de aceptación |
| --- | --- |
| Balanza de apertura | Igual, cuenta por cuenta, a la balanza de CONTPAQi al corte |
| Inventario | Valor de inventario en Odoo = saldo de las cuentas 115 |
| Cuentas por cobrar | Saldo por cliente = auxiliar de clientes al corte |
| Cuentas por pagar | Saldo por proveedor = auxiliar de proveedores al corte |
| Conteo de registros | Registros cargados = registros aprobados en la plantilla |

## Lección de este proyecto

Los catálogos y documentos se cargaron por API, no desde la pantalla. Al revisar los resultados se encontró que las órdenes de compra quedaron **sin condiciones de pago**, porque la carga por API no ejecuta el autollenado que sí ocurre en pantalla. Se corrigió y se agregó al checklist: después de cada carga se revisan los campos que en pantalla se llenan solos.
