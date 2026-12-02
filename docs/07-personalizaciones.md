# 07 · Evaluación de personalizaciones

De tres solicitudes, se aprueba una con Odoo Studio, una como reporte personalizado y una se pospone a la fase 2. Ninguna requiere un módulo programado.

## Criterios de evaluación

1. ¿Lo resuelve el estándar o una configuración? Si sí, no se desarrolla.
2. ¿Es una obligación legal o un requisito de un cliente importante?
3. ¿Cuánto cuesta construirlo y mantenerlo en cada actualización de versión?
4. ¿Se puede hacer con Odoo Studio, sin código?

## Solicitudes

### PER-01 · Manifiesto de residuos peligrosos por viaje (RQ-13)

- **Necesidad:** cada recolección de residuos peligrosos lleva un manifiesto con número, generador, tipo de residuo, cantidad y destino final. Hoy se lleva en papel.
- **¿Estándar?** No. Odoo no tiene un registro de manifiestos.
- **Propuesta:** campos nuevos en la línea del pedido de venta del servicio SV-003 (número de manifiesto, tipo de residuo, kilogramos, destino) y un reporte imprimible, con Odoo Studio.
- **Esfuerzo:** 12 h. **Riesgo en actualizaciones:** bajo (Studio).
- **Decisión:** Aprobada. Es un requisito regulatorio del giro.

### PER-02 · Etiqueta de lote con el formato del cliente principal (RQ-14)

- **Necesidad:** una maquiladora exige su número de parte y código de barras en cada saco de BN-25.
- **¿Estándar?** Parcial. Odoo imprime etiquetas de lote, pero no con el formato del cliente.
- **Propuesta:** reporte de etiqueta basado en la etiqueta estándar, con el número de parte del cliente.
- **Esfuerzo:** 8 h. **Riesgo en actualizaciones:** medio (revisar en cada cambio de versión).
- **Decisión:** Aprobada, condicionada a confirmar el formato con el cliente.

### PER-03 · Cálculo automático de comisiones de vendedores (RQ-12)

- **Necesidad:** pagar comisión por cobranza efectiva.
- **¿Estándar?** Se puede evaluar con las funciones de Odoo en una fase posterior; está fuera del alcance de esta fase.
- **Propuesta:** mientras tanto, reporte de facturas cobradas por vendedor exportado a Excel.
- **Esfuerzo:** 2 h para el reporte.
- **Decisión:** Pospuesta a fase 2.

## Plantilla de solicitud

| Campo | Descripción |
| --- | --- |
| Solicitante y área | Quién lo pide |
| Problema | Qué no se puede hacer hoy |
| Alternativa estándar evaluada | Qué se probó antes de pedir desarrollo |
| Propuesta | Qué se construye |
| Criterios de aceptación | Cómo se sabe que está terminado |
| Esfuerzo y riesgo | Horas y efecto en actualizaciones |
| Decisión | Aprobada, rechazada o pospuesta, y quién la aprueba |
