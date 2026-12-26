# Encabezados de Google Sheets

Crear las ocho pestañas con el nombre exacto y pegar su línea de encabezados en A1. Si queda en una sola celda, dividir el texto en columnas por coma. No incluir datos reales en la prueba.

## Movimientos internos

```csv
periodo,numero_factura,sucursal,familia,fecha,importe
```

## Resumen general

```csv
periodo,numero_factura,numero_factura_proveedor,sucursal_interno,sucursal_proveedor,familia_interno,familia_proveedor,fecha_interno,fecha_proveedor,importe_interno,importe_proveedor,cantidad_internos,cantidad_proveedor,estado,diferencias,accion_sugerida,total_facturas_periodo,facturas_coincidentes,facturas_duplicadas,faltantes_en_proveedor,faltantes_en_interno,con_diferencias,posibles_errores_numeracion
```

## Detalle de inconsistencias

```csv
periodo,numero_factura,numero_factura_proveedor,sucursal_interno,sucursal_proveedor,familia_interno,familia_proveedor,fecha_interno,fecha_proveedor,importe_interno,importe_proveedor,cantidad_internos,cantidad_proveedor,estado,diferencias,accion_sugerida,fecha_ejecucion
```

## Historico de errores

```csv
periodo,numero_factura,numero_factura_proveedor,sucursal_interno,sucursal_proveedor,familia_interno,familia_proveedor,fecha_interno,fecha_proveedor,importe_interno,importe_proveedor,cantidad_internos,cantidad_proveedor,estado,diferencias,accion_sugerida,fecha_ejecucion
```

## Analisis IA

```csv
periodo,numero_factura,numero_factura_proveedor,estado,analisis_ia,posible_causa,prioridad,accion_recomendada,decision_agente,consulta_rag_exitosa,fuentes_consultadas,requiere_revision_humana,fecha_analisis,estado_procesamiento,detalle_error
```

## Revision prioritaria

```csv
periodo,numero_factura,numero_factura_proveedor,estado,analisis_ia,posible_causa,prioridad,accion_recomendada,decision_agente,consulta_rag_exitosa,fuentes_consultadas,requiere_revision_humana,fecha_analisis,estado_procesamiento,detalle_error
```

## Revision estandar

```csv
periodo,numero_factura,numero_factura_proveedor,estado,analisis_ia,posible_causa,prioridad,accion_recomendada,decision_agente,consulta_rag_exitosa,fuentes_consultadas,requiere_revision_humana,fecha_analisis,estado_procesamiento,detalle_error
```

## Solicitar informacion

```csv
periodo,numero_factura,numero_factura_proveedor,estado,analisis_ia,posible_causa,prioridad,accion_recomendada,decision_agente,consulta_rag_exitosa,fuentes_consultadas,requiere_revision_humana,fecha_analisis,estado_procesamiento,detalle_error
```
