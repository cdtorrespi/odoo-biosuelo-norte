# Implementación de Odoo 20 para una empresa de remediación ambiental

Caso práctico de consultoría funcional: levantamiento, Fit/Gap, configuración, pruebas UAT y cierre contable de una implementación de **Odoo 20 Enterprise** con **localización mexicana** para una empresa que combina servicios por proyecto y manufactura.

> **Aviso:** Biosuelo Norte, S.A. de C.V., sus clientes, proveedores y cifras son ficticios. El proyecto se ejecutó en una base de prueba de Odoo Online en diciembre de 2026. El RFC usado (EKU9003173C9) es el RFC de pruebas publicado por el SAT.

## El caso

Biosuelo Norte (Chihuahua, 35 empleados) da servicios de remediación de suelos y transporte de residuos peligrosos, y fabrica dos productos: el **Biorremediador BN-25** (saco de 25 kg) y el **Cordón absorbente BN-CA** (3 m). Trabaja con CONTPAQi y Excel.

| Problema | Objetivo | Solución en Odoo |
| --- | --- | --- |
| No conoce el costo real de sus productos | Costo calculado en cada lote | Listas de materiales, costo por hora de centro de trabajo, costo promedio |
| Anticipos de proyectos mal aplicados | Anticipos en la cuenta 206 y amortizados en la factura final | Factura de anticipo desde el pedido de venta |
| No sabe la rentabilidad de cada proyecto | Margen por proyecto | El servicio de remediación crea su proyecto y cuenta analítica |
| Material e insumos sin control | Existencias por ubicación y por lote | Ubicaciones y trazabilidad por lote |
| Compras sin autorización | Compras mayores a $50,000 aprobadas | Aprobación en dos niveles |
| Cierre contable lento | Asientos generados por la operación | Valuación perpetua y cierre de inventario |

## Alcance

**Módulos:** Contabilidad (localización MX), Inventario, Compras, Fabricación y Ventas.
**Fuera de alcance:** nómina, CRM, comisiones de vendedores y timbrado en ambiente productivo (el timbrado se probó en el ambiente de pruebas del PAC con el certificado de pruebas del SAT).

## Resultados

| Indicador | Resultado |
| --- | --- |
| Compras recibidas con lote y facturadas | 4 órdenes, $92,250 + IVA, coincidencia 100% orden–recepción–factura |
| Costo real BN-25 | $564.50 por saco (precio de venta $1,450, margen 61%) |
| Costo real BN-CA | $179.40 por pieza (precio de venta $520, margen 66%) |
| Anticipo de proyecto facturado | $271,962 (30% de un pedido de $906,540) |
| Diferencia inventario físico vs. contabilidad | $0 después del cierre de inventario |
| CFDI 4.0 timbrado en ambiente de pruebas del PAC | UUID 61FF17BE-F343-455F-9FA4-E68743D209B1 ([XML](evidencia/20-cfdi-prueba-INV-2026-00002.xml)) |
| Pruebas UAT | 11 ejecutadas: 8 aprobadas, 2 aprobadas con observación, 1 fallida (con causa y acción) |

## Flujo implementado

```mermaid
flowchart LR
    subgraph Compras
        A[Solicitud de compra] --> B{"¿Mayor a $50,000?"}
        B -- Sí --> C[Aprobación de gerencia]
        B -- No --> D[Orden de compra]
        C --> D
        D --> E[Recepción con lote]
        E --> F[Factura de proveedor]
    end
    subgraph Fabricación
        G[Orden de producción] --> H[Consumo de lotes de materia prima]
        H --> I[Producto terminado con lote y costo real]
    end
    subgraph Ventas
        J[Pedido de venta] --> K[Proyecto y cuenta analítica]
        J --> L[Factura de anticipo 30%]
        J --> M[Entrega total o parcial]
        M --> N[Factura de lo entregado con costo de venta]
    end
    subgraph Contabilidad
        O[Cierre de inventario] --> P[Balanza de comprobación]
    end
    E --> G
    I --> M
    F --> O
    N --> O
```

## Documentación

| Documento | Contenido |
| --- | --- |
| [01 · Levantamiento y Fit/Gap](docs/01-levantamiento-y-fit-gap.md) | Talleres, proceso actual y futuro, matriz de 14 requerimientos |
| [02 · Plan maestro de solución](docs/02-plan-maestro-de-solucion.md) | Decisiones de diseño por módulo y su justificación |
| [03 · Migración de datos](docs/03-migracion-de-datos.md) | Mapeo, limpieza, orden de carga y cuadres |
| [04 · Scripts UAT](docs/04-scripts-uat.md) | 11 casos de prueba con resultado y evidencia |
| [05 · Plan de capacitación](docs/05-plan-de-capacitacion.md) | Sesiones por perfil y gestión del cambio |
| [06 · Soporte y mejora continua](docs/06-soporte-y-mejora-continua.md) | Incidencias encontradas, causa raíz y mejoras propuestas |
| [07 · Personalizaciones](docs/07-personalizaciones.md) | Evaluación de 3 solicitudes de desarrollo |

Los catálogos cargados en Odoo están en [`datos/`](datos/) y las 19 capturas y el XML timbrado en [`evidencia/`](evidencia/).

## Evidencia destacada

| Trazabilidad del lote producido | Factura con costo de venta |
| --- | --- |
| ![Trazabilidad](evidencia/08-trazabilidad-lote-bn25.jpg) | ![Costo de venta](evidencia/15-factura-con-costo-de-venta.jpg) |
| **Factura de anticipo ligada al proyecto** | **Balanza después del cierre de inventario** |
| ![Anticipo](evidencia/11-factura-anticipo.jpg) | ![Balanza](evidencia/18-balanza-despues-del-cierre.jpg) |

## Pendientes antes de un arranque real

1. Cargar el CSD real de la empresa y usar la razón social exacta de su constancia: el ambiente de pruebas aceptó "BIOSUELO NORTE" con el RFC de pruebas, pero en producción el nombre del emisor debe coincidir con la constancia de situación fiscal.
2. Capturar el RFC y la razón social sin régimen societario de clientes y proveedores (hoy vacíos por ser empresas ficticias).
3. Crear usuarios por rol para que la aprobación de compras aplique (ver UAT-03).
4. Enviar la producción terminada a la ubicación Producto terminado (ver [incidencias](docs/06-soporte-y-mejora-continua.md)).
5. Registrar los costos de obra (laboratorio, maquinaria) con la cuenta analítica del proyecto para medir su margen.

## Autor

Carlos Daniel Torres Pillado, analista de datos con formación en estadística aplicada. Chihuahua, México.

- GitHub: [@cdtorrespi](https://github.com/cdtorrespi)
- Email: [cdtorres.pi@gmail.com](mailto:cdtorres.pi@gmail.com)
