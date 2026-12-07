# Recibos de proveedor visibles en la conciliación POS

**Resultado: corregido y desplegado en staging, versión `19.0.1.2.1`.**
Fecha: 7 de diciembre de 2026. Código: `22b89c9`.

## Causa y corrección

El documento `FACTU/2026/12/0001` de ANA HERROS, id 11677, se creó en
SB Total Padel como recibo de proveedor (`in_receipt`). Estaba publicado,
con total y saldo de $150 MXN. La salida `CSH3/2026/01387`, id 3876,
también pertenece a SB Total Padel y estaba pendiente por -$150 MXN.

El selector filtraba únicamente `in_invoice`. Además, el servicio contable,
los estados derivados y las reservas de OC solo contemplaban ese tipo.
El cambio admite `in_invoice` e `in_receipt` de forma consistente en el
selector y el procesamiento contable, incluida la reversión y el
control de regreso a borrador de documentos pagados desde OC.

Se mantienen los filtros por proveedor, matriz y sucursales, empresas activas,
moneda, publicación y saldo pendiente. Se siguen excluyendo recibos de cliente,
notas de crédito, otros proveedores y documentos en borrador.
El documento real conserva su tipo original; no se convirtió ni se recreó.

## Validación

| Control | Resultado |
| --- | --- |
| Reproducción antes del cambio | Selector oculta el recibo y servicio lo rechaza; regresiones reproducidas |
| Suite local | 51 pruebas, 0 fallas y 0 errores |
| Suite con Enterprise de staging, base desechable | 51 pruebas, 0 fallas y 0 errores |
| Concurrencia local y Enterprise | 5 escenarios aprobados en cada entorno |
| Cobertura añadida | Selección por dominio real de vista, pago y reversión de recibos, mezcla con facturas, IVA desde sucursal y recibos asociados a OC |
| Caso real después de actualizar | Documento id 11677 incluido en el dominio del selector compilado |
| Asistente virtual | Proveedor ANA HERROS; importe propuesto $150; diferencia $0 |
| Cuenta por pagar | Compatible con la sucursal y con partidas acreedoras pendientes |
| Documentos reales | Recibo con saldo $150, sin pagar; salida pendiente por -$150 |

La comprobación del caso real se efectuó por ORM con el administrador normal,
sin modo superusuario en las operaciones contables, usando la vista compilada,
sus filtros efectivos y un asistente sin guardar. No se ejecutó la acción de
conciliar ni se guardaron asistentes. No se realizó una comprobación visual
del selector porque el navegador disponible no tenía sesión iniciada.

Los pagos, reversiones, IVA y flujo de OC se probaron con datos ficticios en
bases desechables; no sobre los documentos reales de Ana Herros.
Las excepciones de serialización de los escenarios concurrentes son esperadas.

## Despliegue y salud

Se actualizó únicamente este addon por SSH, tras comprobar que el código
instalado coincidía con la base del parche y que el candidato coincidía con
el gate. Se conservó copia del código anterior y respaldo PostgreSQL previo.
No se actualizaron otros addons ni se promovió esta versión a producción.

La ventana controlada de staging duró 99.69 segundos, de las 13:43:12 a las
13:44:52, hora de Ciudad de México. El respaldo permanece solo en el servidor:
`/tmp/pos-cash-receipts-staging-20261207/deployment/before-deployment.dump`,
273,376,523 bytes, modo `0600`, catálogo de restauración validado.

Antes y después coincidieron conteos y huellas completas de once tablas:
asientos, apuntes, líneas de caja, pagos, conciliaciones parciales y completas,
sesiones, pagos POS, órdenes de compra, líneas de compra y reservas de efectivo.
También se conservaron las versiones instaladas de los otros módulos.

El cierre de salud de las 13:45:13 confirmó staging activo, HTTP 200,
versión `19.0.1.2.1`, código coincidente con el gate y cero errores nuevos
desde el reinicio final. La base temporal de QA se eliminó.
Producción conserva `19.0.1.1.1`, activa y con el mismo proceso anterior.

## Para volver a probar

Recargar Odoo y volver a abrir **Conciliar con proveedor** en la
[salida CSH3/2026/01387](https://staging-portal.spinbike.mx/odoo/action-1546/3876).
Seleccionar **ANA HERROS** y el documento **FACTU/2026/12/0001** en el campo
**Factura o recibo de proveedor**. El usuario puede confirmar los $150 cuando
revise la aplicación.
