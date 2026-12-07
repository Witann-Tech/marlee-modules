# Despliegue y validación productiva de efectivo POS 1.2.1

**Resultado: versión `19.0.1.2.1` desplegada y validación técnica aprobada.**
Fecha: 7 de diciembre de 2026. Instancia: `portal.spinbike.mx`.
Commit del código liberado: `50b1b3e469a5db9a904e7e2b5635ade6738258ed`.

## Alcance de la liberación

Producción pasó de `19.0.1.1.1` a `19.0.1.2.1`. Incluye:

- Reservar una salida completa para una OC confirmada y aplicar su efectivo
  al publicar facturas o recibos relacionados mediante las líneas nativas de compra.
- Facturación parcial, remanentes reservados y varias salidas para una OC.
- Selección y conciliación de recibos de proveedor publicados, además de facturas.
- Aplicación a documentos ya publicados, reversión y trazabilidad desde la OC.
- Controles de saldo, proveedor, moneda, matriz/sucursales, permisos y concurrencia.

La liberación se preparó en una rama aislada desde el `main` productivo.
Su diferencia contiene solo el addon y su script de concurrencia; no arrastra
otros cambios de staging. Se promovió por fast-forward desde `d3cbbd0`.
En el servidor se actualizaron únicamente los archivos de este addon por SSH,
después de cotejar el código anterior y el candidato mediante SHA-256.
Compras ya estaba instalada y no había módulos pendientes de instalar,
actualizar o eliminar. Las versiones de los otros módulos se conservaron.

## Gate con el runtime productivo

Se utilizó el intérprete, core y rutas de addons de producción, con una base
nueva y desechable `pos_cash_qa`, sin HTTP ni crons. Contabilidad instalada
en el ambiente productivo: `19.0.1.5`; Compras: `19.0.1.2`.

| Control | Resultado |
| --- | --- |
| Suite funcional completa | **51 aprobadas; 0 fallas y 0 errores** |
| Concurrencia | **5 escenarios aprobados** |
| Duración del gate | 177.77 segundos |
| Correspondencia del código desplegado | Huellas del candidato coincidentes |
| Correspondencia del core | Huellas coincidentes con el gate |
| Limpieza | Base temporal eliminada |

La suite cubre facturas y recibos, pagos totales y parciales, matrices y
sucursales, proveedores y empresas incorrectos, divisas no admitidas,
impuestos por pago, reversión, reaplicación, límites de reservas, facturas
con varias OC, permisos, bloqueos fiscales y selector de documentos.

Los escenarios concurrentes verifican: una salida contra dos documentos;
dos salidas contra un documento; dos reservas contra una OC; una salida
contra dos OC; y dos publicaciones con una misma reserva. Los conflictos
de serialización de sus logs son esperados y se reintentan con saldos vigentes.

No se ejecutó `--test-enable` sobre la base productiva ni se copiaron datos
reales a la base de QA.

## Actualización e integridad

Ventana controlada de respaldo, actualización y arranque: **88.28 segundos**,
de las **14:01:24 a las 14:02:53**, hora de Ciudad de México.
Se detuvo producción durante esa operación; staging mantuvo el mismo proceso.
La actualización CLI del addon terminó con código de salida 0.

Antes y después, con el servicio detenido, se compararon los conteos y las
huellas de todos los campos que existían antes de la actualización:

| Tabla | Registros | Resultado |
| --- | ---: | --- |
| Asientos y documentos contables | 12,706 | Huella completa idéntica |
| Apuntes contables | 34,876 | Huella completa idéntica |
| Líneas de banco/caja | 5,210 | Campos de negocio idénticos; auditoría descrita abajo |
| Pagos contables | 3,337 | Huella completa idéntica |
| Conciliaciones parciales | 5,067 | Huella completa idéntica |
| Conciliaciones completas | 5,057 | Huella completa idéntica |
| Sesiones POS | 1,550 | Huella completa idéntica |
| Pagos POS | 18,844 | Huella completa idéntica |
| Órdenes de compra | 537 | Huella completa idéntica |
| Líneas de compra | 1,430 | Huella completa idéntica |

**Auditoría de líneas de caja:** la huella integral de esa tabla cambió al
inicializar los nuevos campos calculados de OC. La comparación de todos sus
campos previos, excluyendo únicamente `write_uid` y `write_date`, coincidió
exactamente. Los importes, fechas de movimiento, empresas, diarios, sesiones,
asientos y estados anteriores conservaron sus valores. Las otras nueve tablas
coincidieron sin excluir sus campos de auditoría.

El modelo de reservas quedó con **cero registros iniciales**. La actualización
no reservó salidas históricas ni aplicó pagos a documentos existentes.

## Comprobaciones sobre producción

Se verificaron por ORM, con administrador normal y sin modo superusuario en
las operaciones contables:

- Menús de Contabilidad/POS y acción del listado.
- Vista del asistente con facturas y recibos de proveedor en el dominio.
- Vista del asistente para vincular una OC.
- Formulario de caja con campos y acciones de OC.
- Vista heredada de Compras y pestaña Efectivo POS.
- Asistentes sin guardar para Padel, El Dorado y Santa Mónica, con resolución
  correcta de su matriz.
- Documentos elegibles encontrados por los filtros efectivos en los muestreos
  de Padel y El Dorado. En Santa Mónica no hubo documento elegible en el muestreo.

Las pruebas financieras se realizaron en QA. Las comprobaciones de producción
fueron de lectura: **0 pagos ejecutados, 0 documentos de negocio creados y
0 asistentes guardados**. Esta validación no incluyó una prueba visual de navegador.

El cierre de salud de las **14:03:55** confirmó producción y staging activos,
HTTP 200 y versión `19.0.1.2.1` en ambos ambientes. No hubo líneas
ERROR/CRITICAL nuevas desde el reinicio final hasta ese cierre. El código y
core desplegados coincidieron con las huellas del gate y no quedaron bases
temporales `pos_cash_qa`.

## Respaldo y acceso

Respaldo previo conservado exclusivamente en el servidor:
`/tmp/pos-cash-production-20261207/deployment/before-upgrade.dump`.
Tamaño **296,034,190 bytes**, permisos `0600`, catálogo validado mediante
`pg_restore --list`. También se conservó el código anterior en el directorio
`source-before` de ese mismo checkpoint. No se descargaron bases ni respaldos.

[Abrir Salidas de efectivo a proveedores](https://portal.spinbike.mx/odoo/action-1571).
Recargar Odoo y volver a abrir los asistentes para recibir las vistas nuevas.
Mantener activas la matriz y las sucursales involucradas. Para recibos o
facturas ya publicados, usar la conciliación directa o **Aplicar a facturas
publicadas** si la salida está reservada para una OC.
