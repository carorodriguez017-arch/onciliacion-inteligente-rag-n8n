# Configuración del cuarto workflow: saldos e informe final de pago

## 1. Hojas adicionales

En el mismo Google Sheet de prueba, conservar las ocho pestañas del workflow principal y crear las tres siguientes con sus nombres exactos:

### Movimientos para saldo

Pegar el contenido de [movimientos_para_saldo.csv](../pruebas/movimientos_para_saldo.csv) a partir de A1, incluyendo encabezados. Utilizar los 17 registros ficticios. Si es necesario, usar la opción de dividir texto en columnas por coma.

```csv
sucursal,familia,estado,fecha,comprobante,moneda,importe,pendiente,debe,haber,saldo,comentario
```

Mantener los campos de texto como texto, fechas en formato ISO (AAAA-MM-DD) o DD/MM/AAAA; importes, Debe, Haber y saldo como valores numéricos sin separadores de miles en su representación de datos. La moneda de la prueba es `$`. Cada cuenta de sucursal y familia empieza con una fila de saldo inicial; en el ejemplo vale cero. No omitir movimientos intermedios. Los recibos RP tienen observación de semana de imputación; no volver a registrar ese mismo pago como otro movimiento de Haber.

### Saldos semanales

Pegar encabezados en A1:

```csv
periodo,semana_inicio,semana_fin,sucursal,familia,moneda,total_facturas,total_pagos,saldo_pendiente,estado,observaciones,fecha_ejecucion
```

### Informe final de pago

En A1, pegar la fórmula siguiente (con separador de argumentos de la configuración regional del Sheet; si usa comas, sustituir los punto y coma fuera de las comillas):

```excel
="Pago del "&REGEXREPLACE('Saldos semanales'!A2;"\d{4}-(\d{2})-(\d{2})";"$2/$1")
```

Combinar A1:D1 y dar formato de título gris, centrado y en negrita. En A2:D2, pegar estos encabezados:

```csv
Sucursal,Mercadería,Insumos,Total
```

No insertar una tabla formal que modifique la lógica de append. El nodo Clear del informe borra solamente A3:D1000, preservando título y encabezados. El nodo Append usa Header Row = 2. Ajustar anchos, bordes, separador de miles y negrita al formato de presentación. El formato del correo HTML se genera dinámicamente en Code, sin depender de formato manual de celdas.

## 2. Importar y configurar n8n

Importar [04_generacion_informe_final.json](../workflows/04_generacion_informe_final.json) en una instancia de prueba. Sustituir la URL de Google Sheets de todos los nodos correspondientes, asignar credenciales Google Sheets OAuth2 y Gmail OAuth2 (propias; no compartir secretos) y confirmar las pestañas. Mantener el Gmail node en Draft/Create con Email Type HTML y Execute Once, sin destinatario durante el ensayo.

Definir período en el nodo Edit Fields `Definir periodo de pago`: semana_inicio = 2026-11-30; semana_fin = 2026-12-06. La fecha de corte es el domingo de la semana seleccionada. Ejecutar manualmente tras comprobar los datos.

La prueba produce 17 filas leídas, nueve saldos desglosados por cuenta y semana, un objeto de informe, ocho filas en el cuadro + lista y un borrador de Gmail. El cuadro de la semana actual suma $80.400; el saldo anterior pendiente es $75.000; el saldo acumulado es $155.400. La semana del 16/11 al 22/11 está pagada y no aparece en el listado.

## 3. Cierre y revisión

El cuarto workflow es independiente del principal: la persona responsable lo inicia después de corregir y verificar la conciliación y cargar los movimientos internos actualizados. No presupone que el otro workflow se haya ejecutado automáticamente ni valida por código una autorización de cierre.

El código reconoce los tipos `Cred` (factura positiva en Debe) y `RP` (recibo positivo en Haber) y moneda `$`; otras convenciones requieren adaptar reglas. Un saldo inicial distinto de cero sin desglose semanal genera REVISAR y bloquea el nuevo informe/correo. Se requiere un historial completo o un detalle de apertura verificable antes de usar saldos reales. La validación de cada saldo disponible presume un extracto completo y ordenado.

Un error antes del nodo de registro final puede dejar la hoja de informe anterior sin actualizar; verificar ejecución satisfactoria y período antes de usarla. Limpiar A3:D1000 es adecuado al volumen de prueba; ajustar el rango al crecer y evitar ejecuciones simultáneas. Cada ejecución satisfactoria crea un nuevo borrador, no reemplaza borradores anteriores. El operador revisa, incorpora destinatarios y decide si lo envía; el flujo no envía correo ni realiza pagos.
