# Refactor comercial de suscripciones: validacion en staging

Registro inicial: 2026-09-28. Rama de trabajo: `staging`.

## Ciclo diario, cierre y devoluciones: 2026-11-26

Alcance exclusivo staging. Base WGS 19.0.1.1.63 y WGS POS 19.0.1.6.26;
Access Control conserva 19.0.2.0.88. Sin cambios en main, produccion,
gateway, payroll, importador bancario u outputs/.

### Correccion comercial

- El diario termina comercialmente al comenzar el dia posterior a su ultimo
  dia inclusivo. La politica compartida de directorio/checkout y el cron usan
  ese mismo limite, aunque auto_close_limit sea cero. Cero conserva su significado
  de no cerrar automaticamente para los planes ordinarios. No se modifica el
  catalogo ni se recalculan compras historicas.
- Se conserva el horario local Mexico y el acceso durante todo el ultimo dia.
  Los diarios vencidos permiten Reinscribir, no Renovar ni cobrar una cancelacion
  de un paquete ya terminado. La reinscripcion utiliza el plan y tarifa destino.
- Caso adicional: mensual vencido dentro de gracia -> pase diario corresponde
  explicitamente a reinscripcion. El servidor firma ese flujo y la interfaz cambia
  titulo, fecha, aviso y accion a Reinscribir antes de agregar al ticket. Un cliente
  antiguo que insista en mandar renewal no puede aplicar una firma reenroll.
  Si el mensual sigue vigente, el diario sigue siendo un cambio futuro pagado.
- Los cambios futuros pagados siguen activandose antes del cierre. Un fallo
  temporal no permite cerrar su origen ni reactivar una cancelacion manual.
- Los candidatos al cron se filtran por plazo y gracia antes de LIMIT: se
  excluyen planes sin cierre, contratos en gracia e inicios futuros. Se conserva
  el caso heredado next=end inclusivo y los pagos futuros pendientes protegidos.
- Los pases diarios cotizados en otro dia deben recotizarse antes de cobrar;
  las retransmisiones de ventas aplicadas mantienen sus recibos y fechas.
  La validacion se ejecuta tambien antes de pedir el cobro a un terminal nativo,
  no solo al validar el ticket. No se simularon terminales bancarios externos.
- Las devoluciones ordinarias se realizan desde la compra mas reciente de la
  misma suscripcion. Una compra posterior no devuelta bloquea la devolucion de
  un ticket anterior antes del cobro/devolucion nativa; asi no cancela otro ciclo
  vigente. Se mantienen devoluciones totales y proteccion contra repeticion.
  Domiciliados siguen revirtiendo exclusivamente las cuotas del cobro original.
- Un cargo de cancelacion puede terminar en la sesion de rescate nativa del
  mismo POS si la original ya cerro. Se conservan empresa, moneda, impuestos,
  posicion fiscal y firma; otra caja o un origen aun abierto no son equivalentes.
  Se comprueba toda la cadena: preflight, validacion previa a _process_order,
  rescate nativo, persistencia, aplicacion comercial y reintento idempotente.
- Una compra aceptada versiona transaccionalmente la fila de su contrato sin
  cambiar write_date ni datos comerciales. La barrera queda fuera del savepoint
  de acceso: un cierre con snapshot Repeatable Read anterior debe reintentarse
  aunque falle esa proyeccion. No se agrega commit, cursor ni conexion al runtime;
  las retransmisiones ya aplicadas no vuelven a versionar el contrato.

### Pruebas automatizadas

Primera iteracion: se detectaron dos errores de permisos en preparacion/consulta
de fixtures y expectativas antiguas de cancelacion/reembolso; se corrigieron los
fixtures y se actualizaron las expectativas para probar la nueva proteccion.
Se repitio la suite completa, no solo las pruebas nuevas.

- ORM Odoo 19 Enterprise, los tres addons, PostgreSQL local desechable:
  **324 pruebas, cero fallos y cero errores**.
- Python independiente: **135 pruebas aprobadas**, incluida concurrencia de
  asignacion de identidad y pago frente a cierre con conexiones PostgreSQL
  reales, sin omisiones. Se verifica rollback de acceso y de pago rechazado.
- Calendario/corte y contratos estaticos del codigo: **15 aprobadas**.
- JavaScript: **72 aprobadas**, incluidos preflight anterior al terminal y
  presentacion/firma de reinscripcion para el destino diario.
- Matriz diaria parametrizada sobre los **1096 dias de 2026-2028**, tres valores
  de gracia y regresos tras 1/2/7/30/365 dias. Matriz ORM con planes semanales,
  quincenales, mensuales, trimestrales, semestrales y anuales; medianoche Mexico;
  recibos repetidos; cambio futuro y fallo temporal; convivencia con otra
  membresia e identidad persistente; devolucion antigua frente a nueva compra.
- Lote ORM: **201 contratos sin cierre + 201 contratos en gracia** no impiden
  seleccionar y cerrar el siguiente contrato exigible con limit=1.

Evidencia local: /tmp/wgs-lifecycle-20261126/. Las pruebas ORM no se ejecutaron
contra la base operativa de staging. El runtime local usa la imagen odoo:19.0 y
el checkout Enterprise local disponible; no se afirma identidad binaria con el
build CloudPepper. Despliegue y verificaciones web se registran a continuacion.

Hallazgo adicional de navegador: al abrir Nuevo cliente con filtro sin resultados
o durante la carga inicial, render() dibujaba el formulario y despues borraba su
estado por la seleccion automatica del directorio. Se extrajo la reconciliacion
de seleccion a una funcion comprobable que conserva un alta independiente en
curso, sin cambiar la navegacion explicita entre socios. Tres regresiones JS
verifican directorio vacio/cargando, cambio de primera fila, conservacion de
captura/camara/feedback y retorno a navegacion normal tras cancelar.

### Validacion web realizada en las dos sucursales

Clientes sinteticos exclusivos: QA WGS 20261126 SM Diario (9517),
QA WGS 20261126 ED Apps (9518) y QA WGS 20261126 ED Gracia (9519).
Se usaron pagos ficticios de staging, nunca terminales bancarios. No se cargaron
fotografias, CURP, telefono ni correo de personas reales.

| Escenario web | Resultado observado |
| --- | --- |
| Alta rapida durante carga inicial / desde filtro vacio | Tras la segunda iteracion, crea el cliente y conserva el formulario |
| SM DAY PASS historico 20/nov | S03659, Cerrada, sin acceso, ofrece Reinscribir y no Renovar |
| SM regreso tras seis dias | Reinscribe 26/nov-26/nov; acceso activo; DIA SM; una persona |
| Devolver primera compra mientras existe otra posterior no devuelta | Rechazo antes del pago; el borrador QA se retiro sin devolucion |
| Devolver ultima compra SM | Devolucion total -99.99; contrato anterior cancelado y sin acceso |
| Reinscribir contrato nativamente cancelado a Horario Especial | Nueva S03662; MENSUALIDAD SM; 26/nov-25/dic; 399.01; acceso activo |
| Devolver la compra historica restante despues de crear S03662 | Permite devolver -99.99 al estar revertida la posterior; S03662 conserva plan, fechas y acceso |
| ED WELLHUB historico 19/nov | S03660, Cerrada; no se confunde precio cero con prueba gratis |
| ED WELLHUB regreso tras una semana | Reinscribe 26/nov-26/nov por cero; acceso activo |
| ED Wellhub vigente a TotalPass | Cotiza 27/nov-27/nov; al pagar conserva Wellhub actual y muestra TotalPass futuro pagado |
| Cancelar sin cargo con futuro pagado | Dialogo advierte; cierra origen y cancela la activacion futura, sin devolver ni borrar el recibo |
| Reinscribir a TotalPass | Aplica 26/nov-26/nov; una persona activa; sin cambio futuro pendiente |
| ED mensual historico con descuento autorizado 100% | S03661; 25/oct-24/nov; dentro de gracia, ofrece Renovar |
| Renovar ese mensual | Cotiza 25/nov-24/dic por 799; no hereda el descuento |
| Cambiar ese mensual vencido a DAY PASS | Formulario cambia visiblemente a Reinscribir con aviso y fecha 26/nov; 99.99 sin descuento heredado |
| Cobrar el DAY PASS anterior | DIA ED; 26/nov-26/nov; acceso activo, no arrastra MENSUALIDAD ED |
| Resincronizacion | Enumera cinco puertas de los sitios autorizados; sin selector; falta de foto explicita, sin confirmar acceso fisico |
| Facturacion en Pago y Ordenes | Recibo/Factura continua deshabilitado |
| Cargo de cancelacion con version final 1.6.26 | S03661 conserva acceso al agregar el cargo; ticket 263-3-000161 por 11.60 (base 10 + IVA 1.60); solo despues del pago queda Cerrada/sin acceso, conservando 26/nov-26/nov |

La comprobacion API previa al ultimo cargo fue solo lectura sobre esos tres clientes: once
recibos aplicados/cancelados segun corresponda y una sola person por socio,
incluyendo archivadas. Identidades observadas 5221/512, 5222/974 y 5223/978
(person/ID global); no se unificaron ni alteraron socios reales.

### Cierre del despliegue y evidencia

- Commits funcionales exclusivos de WGS: `8ba27c2`, `698ea02` y `b6214ca`.
  Se enviaron a origin/staging. Codigo final desplegado: `b6214ca`.
- CloudPepper: Update del addon en staging, reinicio y upgrade exclusivo de
  WGS POS. No se reconstruyo staging desde la base de produccion.
- Aplicaciones verificadas por navegador despues del upgrade: WGS base
  instalada/disponible **19.0.1.1.63**; WGS POS **19.0.1.6.26**;
  Access Control **19.0.2.0.88**. No se actualizaron otros addons.
- Doce recibos ficticios completados en este ciclo web, incluido el ultimo
  cargo de cancelacion. S03661 termina cerrada por esa cancelacion explicita;
  S03660 conserva el diario TotalPass y S03662 el mensual Horario Especial.
  La prueba del cargo no constituye devolucion del pase diario original.
- Resultado automatizado final: **546 pruebas aprobadas** (324 ORM + 135
  Python + 15 calendario/contratos de codigo + 72 JavaScript). Los 1096 dias
  parametrizados son datos de la matriz, no pruebas adicionales a ese total.
- Logs conservados fuera del repo: `orm-final-26.log`, `python-final.log` y
  `javascript.log` en `/private/tmp/wgs-lifecycle-20261126/`.
- Sin fallos funcionales abiertos en la matriz ejecutada. Las carreras usan
  dos conexiones PostgreSQL reales y ORM desechable; no equivalen a una prueba
  end-to-end de dos workers HTTP del servidor operativo.
- Main y origin/main permanecen en `ac7319e7fd44f1c65fa0fe1bb79e87a6d45bea42`.
  No se repararon los 13 contratos historicos reportados ni se escribio en
  produccion. No se modificaron payroll, importador bancario, gateway u outputs/.
  El cierre documental no cambia el codigo funcional desplegado.

Se observaron avisos nativos de impresora no disponible y 502 transitorio al
reiniciar staging. Se descartaron los avisos sin cambiar configuracion de
perifericos; las ventas y devoluciones se verificaron en backend. No se confirma
reconocimiento fisico SpeedFace, impresion fisica ni autorizacion bancaria real.
La matriz parametrizada y las carreras concurrentes se ejecutaron localmente;
no se altero el reloj ni se cerraron sesiones operativas de staging para simularlas.

## Resultado ejecutivo de staging, 2026-11-25

Codigo funcional desplegado: `19c7e60`, WGS POS `19.0.1.6.23`, instalada y
disponible verificadas en Aplicaciones. Base WGS `19.0.1.1.62` y Access Control
`19.0.2.0.88`, sin cambio de version en este trabajo. Main sigue en `7795fd7`.
Solo staging: no se modificaron produccion, gateway, payroll, importador
bancario ni outputs/. Los commits de esta seccion posteriores al despliegue
documentan evidencia; no cambian los assets ni el codigo desplegado.

CloudPepper se opero desde Chrome en staging-portal.spinbike.mx: Update addon
marlee-modules/staging, reinicio del servicio y upgrade de WGS POS desde Odoo.
Verificacion final: Previous commit y New commit ambos `19c7e60`. NO se uso
Rebuild Staging from Production, que reemplaza la base y no corresponde a este
despliegue de codigo. El 502/conexion perdida durante el reinicio fue transitorio;
despues se verificaron respuestas y operaciones correctas en las dos sedes.

### Hallazgos resueltos durante la validacion

1. Upgrade en frio: lecturas previas a crear columnas nuevas causaban
   UndefinedColumn. Campos nuevos con prefetch=False, prueba de esquema anterior
   y upgrade UI real desde `7795fd7` sobre base local desechable. Commit `c611edc`.
2. Cargo de cancelacion: el filtro de empresa exacta omitia el impuesto de matriz
   autorizado para la sucursal; el POS nativo si lo cobraba. Dominio fiscal
   estandar Odoo y guard del total nativo antes de dejar la linea cobrable.
   Commit `19c7e60`. El cargo incorrecto se retiro sin pagarlo ni cancelar.

### Matriz comprobada por navegador

Todas las ventas siguientes son ficticias, en staging, con cuatro clientes
sinteticos QA WGS 20261125. No se usaron clientes reales para cobrar o cancelar.
Los indicadores activos corresponden a la proyeccion en Odoo, no a reconocimiento
fisico en SpeedFace. Se recargaron los assets tras el upgrade de version 23.

| Prueba | Resultado observado |
| --- | --- |
| Alta mensual 1/diciembre | Cotiza 1/dic/2026-31/dic/2026 |
| Alta mensual 2/diciembre | Cotiza 2/dic/2026-1/ene/2027, en ED y SM |
| Venta mensual ED | S03655: 1/nov-30/nov, $799, MENSUALIDAD ED y acceso activo |
| Renovacion mensual pagada | 1/dic-31/dic por $799; S03655 termina 31/dic, sin dia adicional ni solapamiento |
| Cancelacion negativa | -1 rechazado con mensaje; no cotizacion/cobro/baja |
| Volver del dialogo | No cancela ni agrega un cargo |
| Cargo sin pagar y retirado | S03655 conserva estado/acceso; no se pago el cargo incorrecto detectado |
| Cargo ED con impuestos | $116 exactos, base $100 e IVA $16; precio/descuento protegidos |
| Cargo ED antes de pagar | S03655 permanece En progreso con acceso activo |
| Cargo ED pagado | S03655 Cerrada, sin acceso; fechas de la compra ordinaria conservadas |
| Reinscribir tras cancelacion | Cambia correctamente a QUINCENA ED; no arrastra el plan mensual |
| Quincena pagada | 25/nov-9/dic, quince dias inclusivos, $450 y acceso activo |
| Renovacion de quincena | Cotiza 10/dic-24/dic, quince dias y continuidad al dia siguiente |
| Cancelacion cero | Confirmacion directa; no agrega cargo ni ticket, deja Cerrada/sin acceso |
| Anualidad desde diciembre | Cotiza 1/dic/2026-30/nov/2027 |
| Anualidad pagada | S03656: 25/nov/2026-24/nov/2027, $7200, ANUALIDAD ED y acceso activo |
| Cambio anual a mensual | Cotiza 25/nov/2027-24/dic/2027 por $799, no otro ano |
| Cambio pagado diferido | Conserva ANUALIDAD ED actual; muestra TODO INCLUIDO mensual pagado y programado |
| Cancelar con cambio futuro | Dialogo advierte; al confirmar cierra fuente y retira activacion futura, sin devolucion automatica |
| Alta mensual SM pagada | S03657: 25/nov-24/dic, $799, MENSUALIDAD SM y acceso activo |
| Cargo SM con impuestos | $58 exactos, base $50 e IVA $8; activa antes y cerrada despues del pago |
| Origen multisede | SM muestra ANUALIDAD ED como acceso de otra sede; no ofrece renovar/cancelar ese contrato ajeno |
| Domiciliado proporcional | S03658: 25/nov-30/nov, $123.81; mantiene meses calendario y plazo a 31/oct/2027 |
| Domiciliado mes 12 opcional | Permite solo 1+12, total $742.82; no obliga a pagar meses 2-11 |
| Domiciliado despues del alta | Meses 1 y 12 marcados Pagada; permite adelantar desde mes 2 |
| Anticipos domiciliados | Paga meses 2 y 3 por $1238.02; quedan Pagada, siguiente cobro 1/feb/2027; no recobra mes 12 |
| Cancelacion domiciliada | Cierra contrato y acceso, sin generar devolucion; regresion ORM verifica cuotas/pagos intactos |
| Resincronizacion completa | Sin selector; enumera Puertas 1/2/3 ED y 1/2 del sitio QA autorizado |
| Resync sin foto | Diagnostico explicito por puerta: falta fotografia valida; no anuncia exito fisico falso |
| Facturacion | Boton Recibo/Factura sigue deshabilitado en pantalla de pago |

Referencias QA para inspeccion, no para migracion ni reparacion productiva:

- S03655, QA WGS 20261125 Mensual1: tickets 263-3-000147 (alta),
  263-3-000138 (renovacion), 263-3-000148 (cargo), 263-3-000150 (reinscripcion).
- S03656, QA WGS 20261125 Anual: 263-3-000149 (alta) y
  263-3-000152 (cambio mensual futuro), luego cancelacion cero.
- S03657, QA WGS 20261125 SM Mensual: 267-8-000066 (alta) y
  267-8-000063 (cargo).
- S03658, QA WGS 20261125 Domiciliado: 263-3-000151 (1+12),
  263-3-000153 (meses 2+3), luego cancelacion cero.

### Regresion automatizada y limites

- 305 pruebas ORM Enterprise de los tres addons: cero fallos y cero errores.
  Pago nativo, impuestos incluidos/excluidos/posicion fiscal/ancestros, reversa
  transaccional, idempotencia, revision de origen, cancelacion de participantes,
  cartera y cambios futuros, alcance multiempresa, calendario y ciclo de acceso.
- 128 pruebas Python de suscripciones, incluida concurrencia PostgreSQL con
  dos conexiones reales, mas 15 de corte/contratos de codigo: aprobadas.
- 64 pruebas JavaScript: aprobadas. Total 512 comprobaciones automatizadas,
  distintas de las 30 filas de la matriz manual anterior.
- Se uso runtime Odoo 19 con Enterprise y PostgreSQL desechables locales.
  El Python global de la Mac no tenia dateutil: su intento no es un resultado
  funcional; se repitio correctamente dentro del runtime con dependencias.
- Medianoche local, anos bisiestos, crons, carreras y rollback se verifican en
  las suites, no adelantando el reloj de staging ni ejecutando crons masivos
  sobre socios reales. No se afirma concurrencia de dos workers por navegador.
- Impresoras de ambas sedes no disponibles en staging. El aviso aparece despues
  de guardar el pago; se eligio Continuar, nunca reintentar el cobro. La impresion
  fisica y la entrega/lectura facial SpeedFace siguen sin validacion de hardware.
- No se certifica ausencia universal de errores. En la matriz anterior no quedan
  fallos funcionales abiertos; hardware y escenarios no interactivos mantienen
  los limites expresos anteriores. Este trabajo NO autoriza merge a main.

Evidencia fuera del repo y fuera de outputs/:
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-staging-qa-20261125/`.

## Historial de despliegue y pruebas por navegador, 2026-11-25

- La prueba real del cargo de cancelacion detecto IVA duplicado al usar un
  impuesto de la matriz en una sucursal: el filtro de empresa exacta lo omitia
  en la cotizacion, pero el POS nativo lo incluia en el ticket. Version POS
  `19.0.1.6.23`: dominio fiscal estandar de Odoo (ancestros autorizados, nunca
  empresas independientes) y comprobacion del total nativo antes de dejar el
  cargo disponible para cobro. Sin cambios de impuestos/configuracion contable.
- Regresiones locales de esa correccion: 305 pruebas ORM Enterprise, cero
  fallos/errores, y 64 JavaScript aprobadas. Base PostgreSQL desechable; la
  evidencia por navegador de la version 23 se registra al terminar la matriz.
- Navegador antes del ajuste fiscal: alta mensual 1/dic-31/dic y 2/dic-1/ene
  correctas; venta QA S03655 1/nov-30/nov aplicada con acceso; renovacion cotizada
  1/dic-31/dic. Cargo incorrecto detectado, retirado sin pagar y sin cancelar.

- Commit funcional `befe7e7`, enviado a origin/staging. Main permanece en
  `7795fd7`. Solo se incluyeron WGS POS, sus pruebas y esta bitacora.
- CloudPepper: Update addon del repositorio marlee-modules/staging, de
  `355fce7` a `befe7e7`, sin actualizar Enterprise ni reconstruir la base.
  Rebuild Staging es destructivo (reemplaza la base desde produccion) y NO
  se ejecuto. El servicio de staging reinicio con el codigo nuevo.
- El primer upgrade desde Aplicaciones detecto un caso no cubierto por la
  instalacion limpia: la precarga nativa de res.company intentaba leer el
  campo nuevo antes de crear su columna. No se hicieron ALTER manuales en
  staging ni cambios a pagos/suscripciones para resolverlo.
- WGS POS `19.0.1.6.22`: los tres campos nuevos de cancelacion usan
  prefetch=False, permitiendo las lecturas nativas anteriores al upgrade.
  Son datos leidos explicitamente por el nuevo flujo, no en cada lectura
  general de empresa/producto/suscripcion. No cambia la logica comercial.
- Prueba local real: instalar codigo anterior `7795fd7` en una base nueva,
  arrancar con codigo nuevo sin -u y ejecutar button_immediate_upgrade.
  Resultado COLD_UI_UPGRADE_OK. Se agrego tambien una regresion ORM que
  simula las tres columnas aun ausentes y revierte todo al terminar.
- Evidencia local del upgrade: /tmp/wgs-upgrade-20261125/.

## Cancelar paquete desde POS y resincronizar todas las puertas, 2026-11-25

Version local WGS POS `19.0.1.6.21`, que incluye tambien el calendario
inclusivo descrito abajo. Pendientes commit/push, build, upgrade y prueba
por navegador en staging. Main y produccion no se modificaron. No se tocaron
Payroll, importador bancario, gateway ni outputs/.

### Cancelacion explicita, distinta del reembolso

- Boton Cancelar paquete en la tarjeta de una membresia cancelable de la
  empresa del POS. Dialogo con importe total (impuestos incluidos), motivo
  y advertencia sobre todos los participantes y renovaciones futuras.
- Cargo positivo: servicio no recurrente, separado por empresa, con impuestos
  de venta configurados y posicion fiscal del ticket. Se agrega una unidad
  sin descuento, con cotizacion firmada y precio protegido. La membresia
  permanece sin cambios mientras el ticket sea borrador o se retire el cargo.
- Al pagar, baja comercial y cobro comparten la transaccion nativa Odoo.
  Cualquier error comercial revierte el registro del pago y la cancelacion.
- Cargo cero: confirmacion explicita, sin crear un ticket ni modificar el
  cliente o productos del ticket actual. Fallos al verificar la proyeccion
  de acceso revierten esta operacion; no se anuncia exito falso.
- Se cierra el contrato nativo y, si existe, su cartera domiciliada. Se
  detiene la activacion de renovaciones pagadas futuras. El dialogo advierte
  que NO se generan devoluciones automaticas. No se borran pagos ni cuotas,
  no se reescriben fechas pagadas y no se transfieren cobros entre empresas.
- Registro auditable en la suscripcion: usuario, fecha, motivo, importe,
  linea de cargo (si existe), renovaciones detenidas e identificador unico.
  El cargo no se confunde con el pago de una membresia al buscar reembolsos.
- Verificacion antes del pago: titular, empresa origen, moneda, sesion,
  posicion fiscal, impuestos, cantidad, descuento e identidad del contrato.
  Cambios fiscales del titular durante su carga disparan recotizacion en UI.
- Reintentos idempotentes. La revision incluye el ultimo recibo de baja:
  una confirmacion vieja no puede cancelar una reinscripcion posterior aunque
  repita exactamente paquete, participantes, precio y fechas.
- Los bloqueos usan exclusivamente el cursor/transaccion de Odoo. No hay
  commit manual, conexiones externas ni tareas nuevas en segundo plano.

### Puertas autorizadas

- Retirado el selector de equipo de la tarjeta POS. Resincronizar acceso
  solicita todos los equipos activos de los sitios autorizados del paquete.
- No se modifico la politica de acceso por membresia ni se conceden puertas
  ajenas a sus sitios. Se mantiene la consulta del estado por dispositivo.
- Ya no se consulta el catalogo de puertas al construir cada detalle solo
  para alimentar ese selector. La API tecnica de recuperacion dirigida se
  conserva compatible para diagnosticos; el POS normal no envia device_id.
- No se hicieron consultas de inventario ni pruebas contra equipos reales.

### Validacion

- Corrida final Odoo 19 Enterprise/PostgreSQL 16 local: 303 pruebas ORM,
  cero fallos y cero errores, con upgrades de los tres modulos aprobados.
- 128 pruebas standalone de suscripciones, 13 de calendario y 2 de
  sintaxis/contratos aprobadas; concurrencia en una base wgs_test_* separada.
- 63 regresiones JavaScript aprobadas, incluyendo confirmacion/cierre del
  dialogo, cero sin ticket, cargo pendiente, cliente/ticket cambiados,
  posicion fiscal del titular y ausencia del selector de puertas.
- Casos ORM: baja con/sin cargo, domiciliado cerrado nativamente pero activo
  en cartera, cuotas/pagos intactos, renovaciones futuras detenidas, retiro
  del cargo, rollback, importe manipulado, IVA incluido/excluido y mapeado,
  empresas independientes, reintento pagado y confirmacion antigua rechazada.
- Evidencia fuera del repo: /tmp/wgs-cancellation-20261125/.
- Contenedores, volumenes y red de esta validacion retirados al terminar.

## Calendario inclusivo de nuevas compras, 2026-11-25

Alcance: WGS POS `19.0.1.6.20`, exclusivamente en la rama local staging.
Sin cambios a main, produccion, pagos, vigencias existentes, Payroll,
importador bancario, gateway ni outputs/. Pendiente commit/push, build y
upgrade de WGS POS en staging; no hay despliegue remoto en esta intervencion.

### Regla autorizada

- Mensual normal: inicio + un mes calendario - un dia. Ejemplos:
  1/dic/2026-31/dic/2026 y 2/dic/2026-1/ene/2027.
- Quincenal: 15 dias exactos contando el inicio; fin = inicio + 14 dias.
  Los planes nativos de dos semanas representan esta quincena en WGS; el
  catalogo POS expone 15 day, no dos semanas. Los semanales no cambian.
- Anual: inicio + un ano calendario - un dia, tambien si se configura como
  12 meses. Ejemplo: 1/dic/2026-30/nov/2027. No son 365 dias fijos.
- Renovar continua al dia siguiente del ultimo fin pagado, considerando
  tambien las compras futuras ya programadas. Una fecha de inicio nueva
  corresponde a Reinscribir, no a reiniciar una renovacion tardia.
- Acceso por fechas: desde las 00:00 del inicio hasta las 23:59:59 del fin,
  en la zona horaria del negocio. Las restricciones de horario y adeudos
  mantienen sus reglas independientes.
- Domiciliados y paquetes alineados al mes calendario conservan su flujo,
  proporcional y cartera. No se modifican contratos ni cuotas existentes.

### Estructura y compatibilidad

- Calendario comercial version 2 compartido entre cotizacion y validacion
  de aplicacion; sin calculos de fechas nuevos en JavaScript.
- Nuevas compras dejan monthly_cutoff_day en cero: ya no se agrega un dia
  al mensual ni se hereda el corte fijo de la regla anterior.
- Calendario version 1 sigue disponible exclusivamente para reproducir
  cotizaciones historicas firmadas. Una compra pagada y programada antes del
  upgrade conserva sus fechas al activarse; su siguiente compra usa version 2.
- No hay migracion automatica ni reinterpretacion de fechas ya vendidas.
- Las herramientas explicitas de reparacion historica conservan su calculo
  anterior; no forman parte del calculo de nuevas compras.

### Validacion local aislada

- Odoo 19 Enterprise y PostgreSQL 16 desechables, red Docker interna, codigo
  montado de solo lectura; sin servidores remotos ni SpeedFace reales.
- Corrida final de tres modulos sobre el codigo definitivo: 283 pruebas ORM
  sin fallos ni errores, incluida medianoche con ventas mensuales,
  quincenales y anuales. Upgrade de los tres modulos tambien aprobado.
- 128 pruebas standalone de suscripciones, 13 de calendario/corte historico
  y 2 de sintaxis/contratos aprobadas. Concurrencia PostgreSQL ejecutada sobre
  otra base wgs_test_* desechable, sin omisiones.
- 53 regresiones JavaScript aprobadas. Matriz de calendario verifica todos
  los dias de inicio de 2026-2028 y renovaciones consecutivas, incluidos
  meses cortos, cambio de ano y bisiestos.
- Se actualizaron expectativas de fechas de pruebas existentes, incluida
  la transicion mensual-domiciliado: al empezar el 15/oct en lugar del 16,
  el proporcional correcto es 17/31 mas ultimo mes, no 16/31.
- Evidencia fuera del repo: /tmp/wgs-calendar-20261125/.
- Contenedores, volumenes y red desechables retirados al terminar.

## Liberacion de recuperacion dirigida: produccion, 2026-11-17

Autorizacion: promover WGS y gateway a main, desplegar y validar una sola
recuperacion en Puerta 2 de El Dorado, sin pagos ni vigencias. No se repitieron
consultas de inventario a los SpeedFace: se utilizaron los ACK de comandos.

### Promocion y despliegue

- Odoo: merge main `3912425`; arbol identico al staging validado `16d84d9`.
  Los unicos conflictos de historial eran bitacora y version del manifest;
  se conservaron exactamente los archivos validados. El diff productivo excluye
  Payroll, importador bancario y outputs/.
- Build CloudPepper de `3912425` completado. Upgrade exclusivo de Access API
  `19.0.2.0.88` y WGS POS `19.0.1.6.19`; ambas versiones installed/latest iguales.
  WGS base permanece `19.0.1.1.62`, sin upgrade.
- Gateway main `f5e5e07`, version `0.2.1`, compilado con Go 1.25.4 linux/amd64,
  CGO=0, vcs.modified=false. SHA-256 productivo:
  `38d734f1c16642f896d3d9f92f00ff2ef99dbbca188ab6b6654315835fcff2cd`.
  Servicio productivo reiniciado a las 23:46:59 UTC, PID 2021670.
- Se conservaron los cinco cursores y archivos de estado productivos, con cero
  reintentos y sin errores de equipos tras el despliegue. No se copio el filtro
  QA ni la configuracion de staging. Los archivos de estado pasaron de modo 0644
  a 0600. Binario anterior y copia local de los dos archivos de estado conservados
  en el servidor; no hubo pg_dump, copia de base ni transferencia de biometria
  a esta Mac. Staging no se reinicio ni se modifico en el servidor.
- Antes de liberar se repitieron y aprobaron 53 pruebas JavaScript y la suite
  Go con detector de carreras. La evidencia ORM/HTTP/PostgreSQL del ensayo de
  staging se conserva en la entrada del 13/nov.

### Prueba real limitada y resultado

- Socia: Veronica Yoeli Flores Mata, contacto 2089, contrato individual S02328,
  persona existente 2722, PIN 492. Contrato vigente y foto presentes antes de
  intervenir; no se dio acceso a un contrato vencido ni se genero otra identidad.
- Solicitud 1, creada a las 23:51:08 UTC: un unico destino, dispositivo 4,
  Puerta 2, serial `SYZ8253801100`. Unico cambio de esta persona desde la
  solicitud: 41025, upsert dirigido al dispositivo 4, foto incluida y prioridad.
  No se enviaron cambios de esta prueba a otras puertas o socios.
- El ciclo normal del gateway recogio la solicitud; no se forzo un cron ni un
  ciclo global. Comandos 222990/222991/222992/222993 (horario, usuario,
  autorizacion y BIOPHOTO), todos confirmados por el serial correcto con
  Return=0. Ultimo ACK: 23:53:11 UTC, 17:53:11 en America/Mexico_City.
- Odoo confirma solicitud/destino en estado confirmed, sin error. La consulta
  posterior no creo otra solicitud ni volvio a encolar comandos.
- Snapshot de contrato, lineas, venta POS, pagos, movimientos contables e
  identidad identico antes del upgrade y despues de resincronizar. Digest
  SHA-256: `987c7aa311cf60752c7cdfddd3beec2c17f403a9cbfd409d7ea4a65ecbb1af96`.
  No se tocaron pagos, precios, plan, participantes ni vigencias.
- No habia eventos fisicos posteriores de Veronica en Puerta 2 al cerrar la
  comprobacion. Los cuatro ACK acreditan aceptacion de los comandos reales,
  no reconocimiento facial ni paso presencial. Ese paso queda por comprobar
  cuando la socia se presente; no se infiere desde la cache del gateway.

## Recuperacion dirigida de acceso, 2026-11-13: desarrollo en staging

Alcance: Access API `19.0.2.0.88`, WGS POS `19.0.1.6.19` y gateway `0.2.1`.
WGS base sin cambios. No promover esta funcionalidad a main ni desplegarla en
produccion sin validar. El unico push de gateway/main autorizado fue `3035a44`,
que registra exactamente el codigo ya compilado en produccion (verificacion
byte por byte; no represento un despliegue).

### Inventario y diagnostico

Puerta 2 de El Dorado: `SYZ8253801100`, firmware
`ZAM180-NF50VA-Ver3.4.10`. La consulta de solo lectura del 13/nov fue entregada y
rechazada: comandos 219334/219335, ambos Return=-629. No devolvio tablas de
usuarios/autorizaciones. El contador cero del marcador de consulta local no es
inventario fisico. No se enviaron altas, bajas, cambios de foto ni apertura de
puerta en produccion. La cache del gateway si contenia los cuatro PIN reportados,
lo cual acredita su estado logico esperado, no presencia fisica ni reconocimiento.

### Diseno y limites

- La resincronizacion manual pasa por un servicio separado de las operaciones
  comerciales. Se valida sede de origen, permisos POS y equipo autorizado;
  se vuelve a evaluar la politica existente, sin cambiar plan, precio, fechas,
  participantes ni pagos. Mantiene el cursor/transaccion estandar de Odoo.
- Una solicitud agrupa destinos persona/equipo, con token independiente,
  huella de autorizacion y vencimiento de diez minutos. Reutiliza la identidad
  vigente sin renumerarla; si falta, se aplica la proyeccion normal autorizada.
  Sin rostro valido queda fallo explicito, nunca un borrado de foto.
- Se reenvian horario, usuario, autorizacion y rostro aunque la foto sea igual.
  El gateway separa recuperacion de deduplicacion incremental, respeta presupuesto
  de fotos y limita reintentos locales fallidos a tres. Un cambio posterior de
  usuario o baja sustituye la recuperacion anterior. No se entregan comandos
  pendientes caducados.
- El POS permite elegir equipo y consultar estado sin volver a encolar. Solo
  cuatro ACK Return=0 del serial correcto significan comandos confirmados.
  No se confunde encolado/entregado con aplicado; tampoco ACK con paso fisico.
  Fotos, permisos y datos de otra sede no se exponen en la consulta de estado.
- Solicitudes/ACK sobreviven a reinicio; metadatos de gateway acotados a 2,048
  recibos y 24 horas tras caducidad. Los archivos de estado con biometria
  pendiente usan modo 0600. No se agregaron crons, threads ni tareas Odoo.
- Los cambios de reinscripcion y acceso multisede permanecen intactos: Katiuska
  se administra en Santa Monica. Daniel tiene dos pagos comprobados; no se
  recorta su periodo al 29/nov.

### Despliegue y pruebas completadas en staging

- Odoo: base `c7b8d19` y cierre visual `ae40f6d`, build CloudPepper y upgrade
  exclusivos de Access API
  `19.0.2.0.88` y WGS POS `19.0.1.6.19`, ambos installed/latest iguales. Base
  `19.0.1.1.62` sin cambios. Gateway `0.2.1`, codigo final `f5e5e07` en staging.
- Se corrigio el aislamiento del entorno: la URL ADMS clonada apuntaba a 8080
  y ambos servicios compartian ejecutable. Staging usa ahora 18080/18081,
  `/opt/adms-server-staging/bin/adms-server`, sus tokens existentes y archivos
  QA independientes con modo 0600. La API interna de staging quedo autenticada.
  `ORCH_SITE_CODE=QA-WGS-RESYNC-20261113` limita el ciclo a dos seriales ficticios;
  no prepara fotos de los equipos operativos clonados. El filtro vacio conserva
  el comportamiento anterior de todos los sitios; tiene pruebas de regresion.
- La prueba con backlog detecto que fotos ordinarias podian consumir el lote y
  presupuesto antes de la recuperacion. Se corrigio la seleccion de reintentos
  antes de aplicar ambos limites. Una recuperacion completa descarta reintentos
  anteriores solo de la misma identidad/equipo; las bajas posteriores conservan
  autoridad. Regresion con 250 fotos previas, lote=1 y presupuesto=1 aprobada.
- Pruebas locales con fuentes Community/Enterprise instaladas en el servidor,
  copiadas a temporal sin bases ni credenciales: 280 ORM reales (56 Access y
  224 WGS/POS), 135 standalone Python, 53 JavaScript, dos PostgreSQL reales y
  dos HTTP con workers=2 aprobadas. Un placeholder de PostgreSQL se omite en
  standalone y queda sustituido por las dos pruebas PostgreSQL reales.
- Gateway: suite completa aprobada con `go test -race ./...`; 130 casos y
  subcasos reportados por el runner. Incluye preservacion de privilegios,
  igualdad de foto, ACK equivocado/parcial, caducidad, reinicio, revocacion,
  reintentos acotados, cola saturada y aislamiento de sitios.
- Integracion sobre staging: membresia sintetica S03654, persona 5216/PIN 967,
  sitio QA y dispositivos QA Puerta 1/2. Se probaron reenvio de foto identica,
  rechazo BIOPHOTO Return=-629, tres ACK con foto entregada sin confirmar,
  reinicio con ese estado pendiente y cuarto ACK posterior confirmado.
- Navegador POS: seleccionar Puerta 2 preparo un unico destino, mostro el aviso
  pendiente y enfriamiento, y consultar estado mostro tanto el rechazo explicito
  como la confirmacion posterior. Consultar no genera otra recuperacion. No se
  pagaron ni borraron los tickets de prueba antiguos que estaban abiertos.
- La revision visual tambien corrigio el fondo verde generico en resultados
  rechazados, caducados, sustituidos o sin destinos: se usa el estilo de error,
  con regresion propia. No cambia politica ni el envio de comandos.
- El servicio final de staging tiene solo dos cursores QA y cero reintentos.
  Comparacion antes/despues: identidad, plan, fechas, participantes, lineas e
  importe de S03654 identicos; cero ordenes POS para ese contacto. Se utilizo
  una imagen sintetica, no fotos de clientes para el simulador.

### Limite de la validacion y siguiente paso

No se comprobo reconocimiento facial ni paso fisico: los ACK anteriores son del
simulador QA. Puerta 2 real rechazo las dos consultas de inventario probadas;
no se afirma que su inventario este vacio ni que falte especificamente un rostro.
Queda pendiente validar en hardware real con autorizacion de despliegue, sin
confundir un ACK de comando con un evento de acceso permitido.

Produccion de Odoo/main sigue en `024fa06`. El gateway productivo sigue con el
mismo proceso (PID 1907495 desde 12/nov) y SHA-256
`28111b8131c2025f658321724e65524699aa6b17200bba32ec90be1097490794`.
Solo se registro en gateway/main la base ya desplegada `3035a44`; la recuperacion
nueva permanece en staging. No se modificaron pagos, vigencias ni suscripciones
productivas. Payroll, importador bancario y outputs/ quedaron fuera.

## Incidencias WhatsApp: cierre tecnico y liberacion, 2026-11-04

Esta entrada actualiza el estado inicial y la validacion de staging que se
conservan debajo como historial. El usuario autorizo resolver primero en
staging y promover el remedio validado junto con las reparaciones justificadas.

### Codigo y despliegue

- Staging: codigo `0d61a975694179c3fd9921ad037cb1dede9e50c7`, validacion
  `7821bb7631274ea6f7a1d225474ca7770ae8da38`.
- Promocion limitada por cherry-pick con trazabilidad: codigo `2621a0f` y
  documentacion `7eaa4075a9f99648cc12ddcac687678b5e112482` en main. Sus arboles
  coincidian con staging; no se incorporo todo el historial de la rama.
- Build productivo `7eaa407`, upgrade exclusivo de WGS POS completado. API
  confirma installed/latest `19.0.1.6.17`, sin modulos pendientes.
- Access API sigue `19.0.2.0.87`; WGS base sigue `19.0.1.1.62`. Los crons
  productivos de cierre y resincronizacion siguen activos cada hora, sin cambios
  de configuracion. No se lanzo un backup/pg_dump ni se ejecutaron crons globales.
- Payroll, importador bancario y outputs/ quedaron fuera. No se enviaron mensajes
  por WhatsApp ni se cambiaron impuestos, tarifas o configuracion de impresoras.

### Resultado por caso en produccion

| Caso | Resultado verificado | Movimientos financieros |
| --- | --- | --- |
| Luis Eduardo Guerrero Pedroza, S01856 | Recuperada la activacion anual de la linea 27303: periodo firmado 29/oct/2026-28/oct/2027, plan ANUALIDAD ED, siguiente corte 29/oct/2027. Se conserva el inicio historico del contrato, 28/sep/2026. | Venta 15466 y pago 17025 por $7,200 identicos antes/despues; sin nuevo cobro. |
| Berenice Bautista Nieves, S01236 | El directorio vuelve a mostrar su contrato vigente hasta 7/nov, en progreso y con acceso. S02702 cancelado ya no oculta al origen valido. | Ningun cambio de pagos, fechas o acceso manual. |
| Angelica Padilla Castelo, S02187 | Cotizacion fresca de Renovar a Premium 570 domiciliado valida; removida la prohibicion contradictoria del destino. | No existe nueva venta acreditada en la auditoria; no se registro contrato ni pago. |
| Orlando Briceno Leon, S02701 | Cotizacion de octubre por $619 valida sobre la cartera existente; octubre y noviembre siguen pendientes. | Cuatro intentos cancelados no se convirtieron en pagos. Requiere conciliacion si el gimnasio afirma que hubo cargo efectivo. |
| Gilberto Pozo Juarez, S02086 | Prevalidacion de devolucion completa de la cobranza 27769 aprobada. La regresion en staging conserva contrato anual/facturas y revierte solo las cuotas del cobro. | No se aplico ninguna devolucion productiva. Los intentos cancelados no prueban devolucion bancaria; verificar el reporte de doble cargo con el adquirente antes de intervenir. |

Luis: persona 3800 activa, acceso habilitado, sitios El Dorado y Santa Monica;
venta con wgs_access_sync_pending=False y sin error. Upserts 38569/38570 creados
al reparar y last_sf_sync_at actualizado posteriormente. Esa marca acredita
entrega desde Odoo al puente, no confirmacion del dispositivo ni paso fisico.
La reparacion queda en recibo comercial y chatter con digest de aprobacion.
No se recuperaron automaticamente todas las revisiones historicas divergentes.

Carla Jazmin S01905 ya tenia aplicada su semana 28/oct-3/nov; en la fecha de
auditoria no correspondia extenderla. Jafet fue reportado resuelto en el chat.
No se repitieron reparaciones basadas solo en capturas antiguas.

### Alcance de pruebas y pendientes

- 263 ORM reales (45 Access + 218 WGS/POS), 135 standalone Python y 41 JavaScript
  aprobados; un placeholder PostgreSQL omitido, sustituido por dos pruebas
  PostgreSQL reales aprobadas. Dos pruebas HTTP con workers=2 aprobadas.
- En staging: venta por navegador de cambio mensual a domiciliado con meses
  [1,12], diferimiento de beneficios; devolucion/recotizacion sin descuento
  heredado; devolucion con factura nativa y recuperacion anual controlada.
  Reenvios de sync_from_ui sin duplicar pagos. Impresion fisica y paso real por
  SpeedFace no comprobados en staging.
- Produccion: lecturas posteriores confirman versiones, acceso, anualidad y
  pagos inalterados; cotizaciones de Angelica/Orlando y prevalidacion de Gilberto
  sin efectuar ventas/devoluciones.
- Pendiente operativo, no resuelto por inferencia: conciliar con comprobantes
  los cargos/devoluciones reportados de Orlando y Gilberto; confirmar si Angelica
  efectivamente pago y con que ticket. No se declaran todos esos movimientos
  liquidados ni se garantiza ausencia absoluta de cualquier fallo futuro.

Evidencia local fuera de outputs/: production-before.json,
production-preview.json, production-repair.json, production-verify.json,
production-final-health.json y production-luis-annual-repaired.jpg dentro de
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-incidents-20261104/`.
Las evidencias contienen datos operativos y no se agregan al repositorio.

## Incidencias WhatsApp, 2026-11-04: en validacion

Version POS propuesta: `19.0.1.6.17`. Desarrollo exclusivamente en staging;
esta entrada no declara despliegue ni reparaciones productivas realizadas.
Main, outputs/, Payroll e importador bancario sin modificaciones.

- Luis Eduardo Guerrero Pedroza, S01856: venta 15466/linea 27303, $7,200,
  anualidad pagada el 28/oct local; periodo firmado 29/oct/2026-28/oct/2027.
  Sigue programada y su revision historica difiere del origen actual. Se agrega
  recuperacion administrativa dirigida con dry_run, digest, locks y verificacion
  de firma/pago/orden cronologico. No se debilita la activacion automatica ni se
  recalculan sus fechas con el catalogo o la fecha de reparacion.
- Berenice Bautista Nieves, S01236: hay pago POS 13826 por $799 del 7/oct y
  vigencia al 7/nov. Un upsale historico a S02702 cancelado seguia ocultando
  el contrato origen; se distingue historial de sucesion operable. No procede
  retirar acceso por la afirmacion de que no vino al gimnasio.
- Angelica Padilla Castelo, S02187: Renovar ofrece un destino domiciliado que
  una guarda backend prohibia. Se permite la transicion por el mismo servicio
  inicial de cartera, al finalizar el periodo pagado, sin anticipar beneficios.
- Gilberto Pozo Juarez, S02086: la devolucion completa de una cobranza mensual
  no debe cancelar la orden facturada ni todo el contrato de doce meses. Se
  revierten exclusivamente las cuotas liquidadas por esa linea, conservando
  contrato, facturas y pagos historicos. La devolucion total de una compra no
  domiciliada con facturas usa cierre comercial nativo, no action_cancel.
  No se habilitan devoluciones parciales ni una segunda devolucion del cobro.
- Orlando Briceno Leon, S02701: intentos de $619 cancelados; cuotas de octubre
  y noviembre pendientes. No se deduce un pago efectivo de amount_paid en una
  orden cancelada. Carla Jazmin, S01905: nuevo pago de semana del 28/oct ya
  aplicado hasta 3/nov. No reutilizar capturas de octubre para extender periodos.

Pruebas nuevas: sucesor cancelado, transicion mensual-domiciliado con mes 1/12,
devolucion con factura historica, reverso/reintento/recobro de cuota domiciliada,
recuperacion de anualidad legada, firma/contenido de pago, permisos, digest
invalidado y pago posterior. Pendiente: corrida final Enterprise, despliegue y
regresion operativa en staging antes de autorizar la promocion tecnica.

Gate aislado completado: 45 ORM Access + 218 ORM WGS/POS = 263, cero fallos o
errores; dos PostgreSQL y dos HTTP con workers=2 aprobados. 119 standalone
WGS ejecutados (118 aprobados y placeholder PostgreSQL omitido; las dos pruebas
reales de PostgreSQL se ejecutaron aparte), 41 JavaScript aprobados. La prueba
de pago posterior encontro y corrigio un empate de timestamps: se compara por
fecha y luego ID de linea. Evidencia fuera de outputs/:
`/tmp/wgs-20261104-incidents-orm3.log` y
`/var/folders/g4/fxd70d8n40d5mp33wn_z0gr80000gn/T/wgs-isolated.BrIrvH/`.

### Validacion del despliegue de staging

Build `0d61a975694179c3fd9921ad037cb1dede9e50c7`, upgrade POS completado y
version instalada/latest `19.0.1.6.17`, base neutralizada. Se ejecutaron ventas
ficticias por la API publica sync_from_ui con clientes nuevos QA y reenvio de
cada payload para comprobar idempotencia; ninguna base productiva fue escrita.

- Berenice real en la copia de staging: vuelve a progress/S01236, sin cambiar
  pagos, vigencia ni acceso. Su vigencia clonada al 6/nov no se traslada a main,
  donde la fecha auditada es 7/nov.
- UI El Dorado: S03649 de QA VAT, Todo Incluido mensual vigente hasta 4/nov,
  renovada a Premium 570 domiciliado. Primer proporcional $494 + mes 12 $570:
  ticket 263-3-000146 por $1,064 con IVA. El origen conserva plan mensual y acceso
  hasta hoy; la compra queda programada para 5/nov con cuotas [1,12]. La
  activacion en el cambio de dia fue cubierta por el ORM con reloj controlado.
- Santa Monica: cobro QA S03650 de noviembre por $309.51 (50% autorizado),
  devolucion integra -$309.51 y cartera activa; octubre sigue pagado, noviembre
  vuelve a pendiente y sin acceso. En navegador Renovar ofrece de nuevo esa
  cuota al precio completo $619.01, sin heredar descuento. El centavo corresponde
  al catalogo de staging, no se modifica la tarifa congelada de produccion.
- S03652 QA: devolucion total -$799 con factura borrador ligada por el campo
  nativo account.move.line.subscription_id. Cierre comercial correcto; factura
  conservada en borrador, nunca publicada, timbrada ni enviada.
- S03653 QA: reconstruccion controlada de origen mensual divergente y activacion
  anual por dry_run/digest. Plan anual y periodo firmado 4/nov/2026-3/nov/2027;
  mismos registros de pago, sin nueva venta, y acceso habilitado.
- 17 verificaciones adicionales de sintaxis/nombres, corte mensual y payloads
  de dispositivos aprobadas. El POS inactivo se bloqueo por su temporizador
  normal y pudo volver a desbloquearse. La impresora fisica no esta disponible
  en staging: se continuo sin imprimir; no se modifico su configuracion.

Evidencia y fixtures QA fuera de outputs/:
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-incidents-20261104/`.
Los intentos de preparacion de fixtures tambien quedan identificados como QA;
no representan cobros reales ni se copian a produccion.

## Directorio y desconexiones: diagnostico y cierre, 2026-11-04

Esta seccion actualiza el pendiente de rendimiento/disponibilidad del cierre
anterior. Las secciones siguientes conservan el historial de cada build.

**Correcciones desplegadas y verificadas exclusivamente en staging. Main y
produccion sin cambios. No se modificaron pagos, suscripciones ni accesos
operativos; tampoco outputs/, Payroll o importador bancario.**

Runtime: `7f1cfa32e164d56449534ad19f2714e019aa3aad`. Commits funcionales:
`45b3a81` y `7f1cfa3`. Versiones instaladas/codigo verificadas por API:
Access API `19.0.2.0.87` (sin cambios), WGS `19.0.1.1.62` y POS
`19.0.1.6.16`. Base neutralizada, sin upgrades pendientes y crons WGS
66/67/72 conservados inactivos. Main local/remoto sigue en
`ca0910cbaf862fb423a0b1a89ec4980c57a9b3a4`.

### Causas confirmadas de lentitud

- Impacto medio/alto en operacion: consultas N+1 en el directorio. Por contrato
  se buscaban nuevamente los sitios de la sede y se ejecutaban dos `exists()`
  para relaciones ORM ya validadas. Un resumen real genero 6,287 consultas en
  Santa Monica y 4,758 en El Dorado. Los sitios ahora se resuelven una vez por
  lote; se mantienen las validaciones de IDs en las entradas RPC.
- Impacto medio: los cuatro atributos de bloqueo manual se consultaban con
  `get_param` por cada contacto. `_compute_wgs_access_block` ahora lee las claves
  del lote en una sola busqueda, conservando almacenamiento, permisos, motivo,
  fecha, operador e invalidacion existente. No se agrego cache comercial propia.
- Impacto medio: buscar por cliente tambien cargaba y clasificaba todo el
  historial local para comparar nombres de productos. Se coteja el catalogo
  recurrente, incluidos productos archivados/codigos/variantes, y se restringen
  las ordenes desde el dominio antes de clasificarlas.
- Impacto medio/alto en operacion: faltaban indices sobre
  `pos.order.line.wgs_sale_order_id` y `wgs_subscription_source_id`. Tras quitar
  los N+1 todavia habia 10-12 s de demora. El perfil SQL real identifico 6.634 s
  en cuatro selecciones de candidatos y 2.097 s en cuatro busquedas de contratos:
  subconsultas de pagos/historial atravesaban esas relaciones sin indice. Se
  declararon indices `btree_not_null`, creados por el upgrade estandar de Odoo;
  no se altero el dominio comercial para ocultar contratos/pagos historicos.

Archivos principales: `witann_group_subscriptions/models/res_partner.py`,
`witann_group_subscriptions/models/sale_order.py`,
`witann_group_subscriptions_pos/models/sale_order.py` y
`witann_group_subscriptions_pos/models/pos_order.py`.

### Mediciones reales en staging

Tiempo extremo a extremo por XML-RPC, segundos. Antes: una muestra por consulta.
Despues: mediana de tres muestras por la misma consulta, con identico contexto de
empresa. No son un benchmark de carga ni un SLA. Empresa 9 = Santa Monica;
empresa 10 = El Dorado.

| Sede / consulta | Antes | Despues | Reduccion |
| --- | ---: | ---: | ---: |
| Santa Monica, resumen | 15.792 | 2.545 | 83.9% |
| El Dorado, resumen | 12.403 | 2.333 | 81.2% |
| Santa Monica, primera pagina de 51 candidatos | 2.791 | 0.547 | 80.4% |
| El Dorado, primera pagina de 51 candidatos | 2.959 | 0.499 | 83.1% |
| Santa Monica, busqueda QA | 2.915 | 0.198 | 93.2% |
| El Dorado, busqueda QA | 2.544 | 0.171 | 93.3% |

Las 18 respuestas posteriores conservan exactamente los conteos e IDs de la
linea base. Una pareja de resumenes simultaneos termino en 2.807/2.451 s, tambien
sin cambios ni errores. El directorio sigue mostrando la primera pagina antes
del resumen general. No se introdujo TTL, cache persistente ni reintento de cobros.

En una base aislada con 100 contratos, el perfil SQL paso de 329 a 30 consultas
para resumen y de 580 a 31 para pagina; la busqueda puntual paso de 119 a 19.
Los presupuestos de consultas se prueban contra ORM real, no solo mocks.

### Desconexiones: evidencia y limites

- Se reprodujo `502 Bad Gateway` al autenticar por API durante el reinicio del
  backend que provoca el build de CloudPepper de `7f1cfa3`. Ese intento no llego
  a ejecutar el upgrade ni operaciones comerciales. Tras terminar el build, la
  autenticacion y el upgrade funcionaron normalmente.
- En el core exacto de Odoo 19 (`29cf86bd012cd3bf2a145a4ae3c6266f2b6f9034`),
  `addons/web/static/src/core/network/rpc.js` convierte HTTP 502 en
  `ConnectionLostError`; tambien usa ese error para fallos de transporte y
  respuestas no JSON. El mensaje por si solo no demuestra una falla de red local.
- Fuera del build, las 20 lecturas finales del directorio, su uso por navegador y
  ocho sondas `/web/health` terminaron sin desconexiones. Las sondas devolvieron
  HTTP 200 en 0.196-0.303 s. Consola de la pestaña POS sin errores/advertencias
  durante la comprobacion final de apertura, busqueda, filtros y detalle.
- CloudPepper muestra actualmente aproximadamente 8 GB de RAM, cuatro CPU y dos
  workers por instancia. La vista agregada de 24 h no mostro saturacion sostenida
  de memoria/CPU. No se alteraron workers, limites, proxy ni infraestructura
  compartida; esa vista no descarta picos breves, reinicios u OOM historicos.
- La causa demostrada de una ventana de indisponibilidad es el reinicio durante
  el despliegue. **No se atribuyen retroactivamente todas las desconexiones
  anteriores al build**: faltan las entradas historicas de error del proxy y del
  sistema para correlacionarlas. Se redujo la ocupacion de workers por el
  directorio, pero eso no prueba que causara cada desconexion previa.
- No se encontro evidencia de transacciones o bloqueos persistentes despues de
  las operaciones del gate de dos workers. El gate distingue el arranque inicial
  del servidor y mantiene comprobaciones inmediatas/estrictas tras cada operacion.
  Esto no sustituye una prueba prolongada de RSS ni un diagnostico del OOM de
  backups. Los cursores/entornos de peticion siguen gestionados por Odoo.

### Pruebas y preservacion de datos

- Gate final Enterprise/community con los mismos commits de Odoo que staging:
  45 tests Access + 210 tests WGS/POS = **255 ORM**, cero fallos/errores.
- Ocho nuevas regresiones: sitios por lote, presupuesto de resumen/pagina,
  busqueda selectiva de contactos, codigos/nombres y archivo de productos,
  exclusion de lineas no recurrentes, lectura y aislamiento de bloqueos, e
  indices validos fisicamente presentes en PostgreSQL.
- **135 tests Python standalone aprobados**, mas un placeholder de PostgreSQL
  omitido al ejecutarse sin DSN. La prueba real de PostgreSQL se ejecuto aparte:
  **2 tests aprobados**. **40 tests JavaScript aprobados**, sin omisiones.
- **2 tests HTTP con dos workers aprobados**: colisiones forzadas, reintento
  nativo real de Odoo, diez solicitudes repetidas, identidades unicas y ningun
  `idle in transaction`/bloqueo del asignador retenido tras las operaciones.
- Se hicieron explicitas las vigencias de fixtures de acceso/multisede que antes
  dependian del valor inicial de `next_invoice_date` y fallaban segun el dia de
  ejecucion. No se cambio la regla productiva para hacer pasar esas pruebas.
- Verificacion final solo lectura de las 18 ventas QA existentes: 17 aplicaciones
  de membresia unicas, sin facturas ni sincronizaciones pendientes, nueve persons
  activos distintos, mismas vigencias, participantes, pagos domiciliados y
  ventas visibles en ambas bitacoras. No se registraron nuevas ventas QA.

Evidencia local, fuera de outputs/:
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-perf-20261104/`.
Incluye linea base, tres muestras finales, lectura concurrente, resumen del
perfil SQL real, gate completo, verificacion QA y capturas de build/directorio.
El perfilador temporal se desactivo y su disponibilidad global se restauro al
valor anterior; no quedo captura corriendo.

## Reporte ejecutivo de cierre, 2026-11-04

**Codigo corregido y desplegado exclusivamente en staging. Sin promocion a main
ni modificaciones productivas. Resultado aprobado en los escenarios ejecutados;
no se promete ausencia absoluta de fallos fuera de esta cobertura.**

Runtime desplegado: `35cc33c2d4d3f74a7faed3cbbfff101bee3cd92a`.
Access API `19.0.2.0.87`, WGS base `19.0.1.1.61`, WGS POS `19.0.1.6.14`.
Build y upgrades verificados por API contra staging-portal.spinbike.mx, base
neutralizada. Main/origin-main conservan `ca0910cbaf862fb423a0b1a89ec4980c57a9b3a4`.
Los cambios posteriores de esta bitacora y cobertura de proveedores son solo
documentacion/tests; no cambian el runtime desplegado. Outputs/, Payroll e
importador bancario no se tocaron.

### Correcciones principales

- El calendario comprado queda firmado y se verifica contra plazo, unidad,
  corte y alineacion, no solo contra sus propias fechas. Plan/precio/paquete
  destino provienen del catalogo o de la cartera domiciliada correspondiente.
- Venta, pago y aplicacion comercial comparten la transaccion nativa. Las
  postcondiciones verifican plan, estado, fechas y participantes. Se conserva
  idempotencia de UUID/linea y no se reabre un contrato expirado al reenviar un
  pago viejo. Los cambios de beneficios esperan al fin del periodo actual.
- La entrada sync_from_ui es inmutable por intento: core consume una copia
  profunda, no los argumentos RPC que Odoo reutiliza al reintentar. Este fallo
  se descubrio con dos clientes HTTP reales y se corrigio en la frontera del
  flujo, no mediante excepciones para personas o productos especificos.
- Se eliminaron caches comerciales propias que retenian recordsets y precios
  retirados. Se preservan permisos POS/empresa antes de elevar la aplicacion
  interna; no se conceden permisos Sales generales al cajero.
- Se corrigieron invalidacion de bloqueo manual, edicion de motivo, flush del
  ciclo domiciliado anterior y flush antes del SQL de expiracion nativa. La
  evaluacion de vigencia usa una sola fecha local de negocio.
- Se verifica la proyeccion de acceso antes de darla por terminada. Fallar la
  proyeccion no vuelve a cobrar ni extiende otra vez la vigencia; mantiene retry
  operativo. El asignador de identidades rechaza permisos antes del lock y
  fuerza el reintento estandar de Odoo ante snapshots concurrentes antiguos.
- Los cuatro formularios exigen cotizacion firmada lista antes de tocar el
  ticket; precio cero autorizado sigue siendo valido. Cambiar fecha durante
  la primera consulta invalida y recotiza. Respuestas/errores viejos y modales
  cerrados ya no sobreescriben estados nuevos.

### Pruebas ejecutadas

| Capa | Resultado final |
| --- | --- |
| ORM Odoo 19 Enterprise real | 45 Access API + 202 WGS/base/POS = 247 aprobadas, cero fallos/errores |
| Python aislado | 135 aprobadas; un placeholder PostgreSQL omitido sin DSN en ese comando, ejecutado aparte |
| JavaScript real de los modulos | 40 aprobadas, sin omisiones |
| PostgreSQL 16 Repeatable Read | 2 aprobadas con conexiones reales, rollback y locks |
| HTTP Odoo con workers=2, DB desechable | 2 aprobadas: colisiones reales, reintentos nativos e identidad estable; sin idle-in-transaction ni lock residual |
| Staging, clientes HTTP concurrentes .14 | Alta: uno cobra y otro rechaza historial. Renovacion: uno extiende y otro rechaza revision vieja. Dos reenvios adicionales no duplican pago/plazo |
| Navegador, ambas sucursales | 15 tickets ficticios; mas 3 tickets del smoke HTTP = 18 ordenes QA pagadas, incluido reembolso y venta normal |
| Comprobacion final por API | 18 UUID unicos, 17 aplicaciones de membresia unicas, cero facturas, cero pendientes/errores de proyeccion, 9 personas activas distintas |
| Gate estatico | Sintaxis Python/JS/shell, nombres globales, registro de tests y diff sin errores |

La matriz de navegador es acumulativa de los builds de este pase; cada fallo
encontrado se repitio despues de su correccion. No se afirma haber revendido
las 15 operaciones completas despues de cada build. Sobre .14 se repitieron
el gate automatizado completo, concurrencia comercial real y checkout
domiciliado SM por navegador; todas las ordenes anteriores se comprobaron de
nuevo por API al cierre.

Los tests Enterprise se ejecutaron en una base local desechable, red Docker
interna, puertos no publicados y limites de memoria. No se ejecuto test-enable
contra la base operativa de staging. Contenedores/red de prueba eliminados al
terminar. Los crons de la copia de staging permanecen inactivos; los tests de
cierre, activacion y limites de dia se ejecutaron en la base desechable.

### Matriz operativa observada

| Flujo | Evidencia / resultado |
| --- | --- |
| Alta mensual ED | S03637 / POS13940, $799, 3/nov-3/dic inclusive, siguiente corte 4/dic; acceso activo |
| Renovar individual a pareja futura | POS13941, $1398.99, 4/dic-3/ene; actual individual intacto, participante futuro sin acceso anticipado |
| Day Pass retroactivo y cambio a mes | S03638 / POS13942-13943, dia 1/nov exacto; compra mensual 3/nov-3/dic por $799, plan mensual y acceso habilitado |
| Domiciliado ED primer + ultimo | S03639 / cartera159 / POS13944, 15/sep-30/sep proporcional + cuota12, $949.15; dos adeudos, sin acceso |
| Abono y liquidacion domiciliada | POS13945 paga octubre: sigue sin acceso. POS13946 paga noviembre y diciembre: cero adeudos, acceso activo, anticipo permitido |
| Alta con descuento SM | S03640 / POS13947, 25% cotiza $599.25; 100% aplicado con plazo completo y sin ingreso |
| Renovacion posterior al descuento | POS13948, $799 con descuento cero, sin heredar autorizacion previa |
| Reembolso | POS13949, -$799 total, cancela y retira acceso. Parcial y duplicado rechazados antes de otro pago |
| Semestral a mensual diferido | S03641 / POS13950-13951: semestre hasta 2/may/2027; compra mensual $799 para 3/may-3/jun, plan15 en snapshot. No hereda seis meses ni adelanta beneficios |
| Restauracion del borrador | UUID 0d66708e-80d4-4c25-b974-9137820a1d34 sobrevive recarga con metadata; una sola venta/aplicacion |
| Reinscribir cancelada como pareja | S03642 / POS13952, titular correcto y dos participantes elegidos; dos accesos activos, historial cancelado conservado |
| Edicion de participantes | Retirar QA9493 suspende solo a esa persona; restaurarlo vuelve a dos activos. Plan, plazo y pagos intactos |
| Producto sin tarifa | Producto QA1823 rechazado, envio deshabilitado; cambiar a paquete valido recupera flujo. Sin venta/contrato para el producto defectuoso, luego archivado |
| Venta ordinaria | POS13953, agua $17, sin contrato/persona de suscripcion; no bloquea posterior primera membresia |
| Alta HTTP previa al fix | QA9497 / POS13954: una sola venta, sin duplicados; el mensaje incorrecto del segundo intento detono .14 |
| Alta/renovacion concurrente .14 | QA9498 / S03644 / POS13955-13956: dos ventas totales, una alta y una renovacion, no cuatro. Reenvio no extiende de nuevo |
| Domiciliado SM solo proporcional | QA9495 / S03645 / POS13957, $577.74, 3/nov-30/nov; solo cuota1 pagada, cuota12 no forzosa, acceso activo |
| Bloqueo/desbloqueo/resync | API dirigida QA9491, motivo no desbloquea; acceso restaurado y resumen comprobado, sin tocar pagos |
| Facturacion e informacion | Recibo/Factura deshabilitado en pago e historial; Informacion deshabilitada con producto seleccionado |
| Bitacoras | Accesos muestra 00:00-23:59 locales. Historial API contiene los 18 tickets: 11 SM y 7 ED, sin perder ventas nocturnas por UTC |
| Proveedores externos | Cuatro regresiones ORM nuevas: Wellhub/TotalPass, rechazo ADMS, puerta de otra empresa y proveedor invalido; HTTP simulado, no apertura fisica |

Las altas de navegador se hicieron despues de las 18:00 locales, incluso a las
23:xx, y conservaron 3/nov aunque UTC ya era 4/nov. Los importes citados incluyen
IVA cuando corresponde y coinciden entre cotizacion, ticket y pago. Las
diferencias de un centavo respecto de nombres comerciales como 619/1399 son los
importes efectivos del catalogo/impuestos de esta copia; no se alteraron tarifas
reales para maquillar la prueba.

Ademas, ORM cubre CURP/edad/prueba unica, quincena/trimestre/semestre/anual,
reinscripcion mismo/distinto paquete alineado con proporcional, legacy
domiciliado con plan/precio historico distintos, ciclos y pagos conservados,
colas futuras encadenadas, fallo de acceso, ultimo dia completo, fin de mes y
recuperacion de corte, crons WGS vs nativos, multisede y horarios, auditoria
dirigida y rollback de postcondiciones. No se presenta como si todos esos
escenarios se hubieran repetido tambien por navegador.

### Limites y riesgos restantes

- Integracion fisica: no se abrieron puertas ni se enviaron comandos a SpeedFace
  productivos. Falta una prueba con dispositivo/gateway de laboratorio aislado.
  Tampoco hubo impresora disponible; se comprobo recibo/logica, no impresion fisica.
- Red/disponibilidad: hubo ConnectionLostError y cargas lentas del POS durante
  el pase. Los tickets se recuperaron sin duplicarse y se corrigieron estados
  obsoletos de interfaz; no hay evidencia suficiente para atribuir esas
  desconexiones a Odoo, al proxy o a la red local. Requiere correlacion de metricas
  antes de afirmar que la disponibilidad es estable. No se declara resuelto el
  incidente OOM de pg_dump con estas pruebas.
- Rendimiento, severidad media: resumen general SM 14.653 s y ED 12.243 s frente
  a linea base 17.240/14.633 s. Son muestras aisladas, no benchmark de carga.
  Sigue pendiente perfilar/reducir el costo global del directorio en otra
  iteracion controlada; no se introdujo cache persistente para esconderlo.
- Memoria: el gate demuestra liberacion transaccional/locks, no estabilidad RSS
  bajo horas de carga o backups concurrentes. El pool estandar Odoo puede mantener
  conexiones abiertas reutilizables; no necesitan cierre manual desde el cron.
  Falta soak/telemetria en infraestructura equivalente a los 4 GB del servidor.

**Conclusion:** las fallas reproducidas en el alcance comercial se corrigieron
con regresiones y se validaron sobre .14; no quedan fallos comerciales conocidos
en esos escenarios. Esto no equivale a certificar todos los equipos, redes y
combinaciones futuras. Main queda sin tocar y no se autoriza liberacion implicita.

### Evidencia y repeticion

Evidencia local de esta ejecucion:
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-qa-20261103/`.
Incluye capturas y comprobaciones finales QA, sin llaves API. Logs del ultimo
gate: `/tmp/wgs-20261103-enterprise-final.log` y
`/var/folders/g4/fxd70d8n40d5mp33wn_z0gr80000gn/T/wgs-isolated.7NboIb/`.
Concurrencia staging: `/tmp/wgs-qa-20261103/concurrent-checkout14.log`.
Las secciones anteriores/intermedias de abajo se conservan como bitacora;
este cierre prevalece sobre sus estados de "pendiente" y conteos provisionales.

## Gate Enterprise y correcciones integrales, 2026-11-03

Esta entrada sustituye los pendientes tecnicos de la entrada anterior. Solo
staging: main, produccion, outputs/, Payroll e importador bancario sin cambios.
Versiones preparadas: API 19.0.2.0.87, base 19.0.1.1.61, POS 19.0.1.6.11.

Hallazgos reproducidos y corregidos:

- El cajero no tiene permisos Sales para aplicar una compra. La aplicacion
  interna usa sudo solo despues de validar rol POS y acceso de escritura a
  la orden/empresa; la venta y sus invariantes siguen validados. Tests de cajero
  sin Sales, usuario no POS y caja de otra empresa.
- Se eliminan caches comerciales propias del Environment: retenian recordsets
  y precios/planes retirados despues de editar el catalogo. El ORM gestiona su
  invalidacion. La lectura privilegiada se limita al catalogo seleccionado.
- El bloqueo manual invalida sus campos calculados tambien en entornos sudo;
  editar solo la razon no desbloquea ni muta el diccionario recibido.
- El cambio de ciclo domiciliado hace flush del estado del ciclo anterior antes
  del INSERT sujeto al indice parcial. Conserva cuotas y pagos anteriores.
- La expiracion nativa hace flush de sus campos antes del SQL de Odoo. No agrega
  cursores, commits ni transacciones manuales. La evaluacion de acceso usa una
  sola fecha de negocio, incluida la cartera, para evitar decisiones mixtas
  alrededor de medianoche.
- El directorio conserva sudo y prefetch al agrupar suscripciones y evalua los
  reemplazos de origen por lote. Incluye ID/nombre de suscripcion en su respuesta.
- Access API rechaza permisos antes de adquirir el lock del asignador; un
  usuario no autorizado no ocupa ese recurso. No cambia IDs ni protocolo facial.

Validacion real en PostgreSQL 16 y Odoo 19 Enterprise, en red Docker interna,
base desechable, sin puertos publicados ni conexiones a bases operativas:

- 45 pruebas ORM Access API y 197 WGS/base/POS: cero fallos y errores, sin omitir
  los escenarios comerciales. Se corrigieron fixtures obsoletos para Odoo 19,
  impuestos multicompania e identidades Studio solo en la base desechable.
- Dos pruebas PostgreSQL con conexiones Repeatable Read y dos HTTP con workers=2
  aprobadas. Tres colisiones simultaneas forzadas ejecutaron reintentos nativos
  (12 mensajes de serialization/retry), IDs distintos y positivos. Diez ciclos
  HTTP adicionales conservaron identidad y liberaron transacciones y locks.
- El consumo Docker frio/caliente observado fue 98/368 MiB; no demuestra fuga
  ni estabilidad a largo plazo. No se presenta como una prueba de soak/RSS.
- Evidencia: /tmp/wgs-20261103-enterprise-worker-gate2.log y
  /var/folders/g4/fxd70d8n40d5mp33wn_z0gr80000gn/T/wgs-isolated.NNVWC4/.
- Primer QA por navegador en staging: cliente sintetico 9488, S03637, POS13940,
  recibo 263-3-000137, $799 efectivo ficticio. Mensual 3/nov-3/dic inclusive,
  siguiente corte 4/dic, persona 5199 habilitada y sin pendiente de proyeccion.
  No se generaron facturas. Falta repetir la matriz tras este nuevo upgrade.

Pendientes: desplegar estas tres versiones, ampliar matriz de navegador en
ambas sucursales, comparar directorio y emitir reporte ejecutivo. La entrega
fisica a SpeedFace no puede verificarse con el gateway aislado; no se opera
hardware productivo ni se habilitan crons globales sobre datos clonados.

### Segundo pase por navegador

- Build 157ddf7 y upgrade de los tres addons confirmados por API: .87/.61/.11.
  Directorio: SM 14.653 s, ED 12.243 s; conteos congruentes con los ocho contactos
  sinteticos de este pase (no se corrigen clientes clonados). Sigue siendo una
  consulta costosa; la diferencia de tiempo no equivale a un benchmark de carga.
- Renovacion individual a pareja de S03637: ticket 263-3-000139, POS13941,
  $1398.99 con IVA, periodo programado 4/dic/2026-3/ene/2027. El contrato vigente
  conserva producto individual y participante original; no se adelanta acceso.
  Una interrupcion de red previa al pago se recupero con el mismo UUID. El
  reenvio nativo encontro paid y no duplico la operacion. Sin impresora de prueba.
- Se reprodujo una carrera adicional: cambiar fecha durante la primera consulta
  del producto dejaba el calendario anterior en alta/reinscripcion, porque aun
  no habia un plan en el snapshot. POS .12 reinicia la misma consulta con el
  guard de solicitudes existente y la fecha actual. Dos regresiones reproducen
  respuestas invertidas y comprueban calendario, loading y rechazo de la vieja.
  Total JavaScript: 29 aprobadas. No se cobro el ticket que expuso esa carrera.
- La repeticion en .12 confirma fecha del Day Pass elegida durante la consulta:
  S03638 del 1/nov al 1/nov, POS13942; renovacion POS13943 por $799 aplica
  MENSUALIDAD ED 3/nov-3/dic, corte 3, acceso habilitado. No hereda DIA.
- Cartera QA159/S03639 retroactiva 15/sep: POS13944 paga cuotas 1 y 12 por
  $949.15; conserva dos adeudos y sin acceso. POS13945 paga octubre por $619.01,
  queda noviembre pendiente y sin acceso. POS13946 paga noviembre y diciembre
  por $1238.02: cero adeudos y persona 5201 habilitada en ambas sedes. Permite
  cotizar enero aun estando al corriente. Importes con IVA en tarjetas/ticket.
- Bloqueo/desbloqueo/resincronizacion dirigidos por API solo al QA9491: motivo
  editado conserva bloqueo; vuelve a enabled al desbloquear. Pagos intactos.
  El dialogo nativo de Chrome bloqueo la automatizacion de esa pestaña; el
  mismo flujo backend se completo por API. No se atribuye a una fuga Odoo.
- SM QA9494/S03640: 25% cotiza $599.25; 100% autoriza y aplica POS13947 con
  importe cero y plazo mensual integro. Renovacion POS13948 vuelve a $799 con
  descuento cero. Reembolso total por navegador cancela y retira acceso;
  preflight API rechaza parcial y segundo reembolso sin crear pagos nuevos.
- Navegador detecto desconexiones transitorias de RPC, distintas de excepciones
  comerciales: el mismo ticket se recupera sin doble venta. No se afirma causa
  de infraestructura sin metricas de red/servidor. POS .13 unifica readiness:
  los cuatro formularios y sus handlers exigen cotizacion firmada cargada antes
  de tocar cliente/ticket, sin rechazar precio cero. Una busqueda vieja fallida
  no sobreescribe otra nueva; cerrar el modal impide render tardio. 40 tests JS
  aprobados, incluidos errores, cierre de modal y render real de los formularios.
- El pase adicional de concurrencia HTTP en staging (.13) encontro consumo de
  argumentos entre reintentos: un alta se aplicaba una vez, pero el otro intento
  devolvia "Falta la configuracion" en lugar del rechazo de historial esperado.
  Core y WGS hacen pop de metadata y modifican comandos anidados sobre los mismos
  objetos que reutiliza service.retrying. No se duplico ni se volvio a cobrar.
- POS .14 establece propiedad de los argumentos en sync_from_ui: entrega a core
  una copia profunda local por intento; conserva intacta la entrada RPC original.
  No crea Environment, cursor, commit, retry propio ni cache persistente. La
  copia vive solo durante la llamada y es proporcional al payload del ticket.
- Nueva regresion ORM fuerza SerializationFailure despues de consumir el payload
  nativo, revierte el savepoint, repite los mismos argumentos y reenvia el pago
  ya aplicado: una linea, un pago y una vigencia; argumentos intactos. Dos tests
  aislados adicionales comprueban consumo profundo y repeticion, no solo un pop
  superficial. Gate repetido: 45 ORM API + 198 base/POS, 2 PostgreSQL y 2 HTTP con
  workers=2 aprobados. Python aislado: 135 aprobadas y un placeholder omitido por
  no suministrar DSN en ese comando; PostgreSQL se ejecuto por separado. JS: 40.
  Evidencia /tmp/wgs-20261103-enterprise-rpc-retry.log y wgs-isolated.bb7tmr/.
- Pendiente desplegar .14 y repetir el alta/renovacion HTTP concurrente y un
  checkout por navegador; no se cuenta ese escenario como aprobado aun.

## Validacion integral de los tres addons, 2026-11-03

Alcance autorizado: access_control_api, witann_group_subscriptions y
witann_group_subscriptions_pos, exclusivamente en staging. Main y produccion
no se modifican; outputs/, Payroll e importador bancario quedan fuera.

- Despliegue de los invariantes descritos abajo: API 19.0.2.0.86, base
  19.0.1.1.60 y POS 19.0.1.6.10. La matriz comercial sigue abierta hasta
  completar pruebas ORM y navegador; no es una aprobacion para produccion.
- Repeticion local: 132 tests Python de suscripciones/calendario/contratos de
  fuente, 2 de payload de administrador y 27 JavaScript aprobados. Dos pruebas
  PostgreSQL de concurrencia y 44 ORM de Access API tambien aprobadas.
- El primer intento comercial se detuvo antes de ejecutar tests: Community
  de la imagen oficial (agosto) es anterior a Enterprise instalado en staging.
  No se cuenta como aprobado. El runner admite WGS_COMMUNITY_SOURCE y
  WGS_ENTERPRISE_ADDONS fijados para repetir con versiones compatibles.
- Enterprise obtenido mediante acceso licenciado, revision de staging
  ef5d91503c8951a2fdd905f257d1e2c0af689366. Community de la misma fecha:
  29cf86bd012cd3bf2a145a4ae3c6266f2b6f9034. No se actualiza el core del servidor.
- Se corrigieron nombres obsoletos solo en fixtures POS para Odoo 19: type,
  product_uom_id y group_ids. El gate de sintaxis y registro se limita a los
  tres addons; la suite conjunta incluye sus 235 tests registrados.
- Linea base del resumen por API: Santa Monica 17.240 s, El Dorado 14.633 s.
  Se compararan conteos y tiempos despues del upgrade, antes de crear datos QA.
- Staging neutralizado; dispositivos con ultima sincronizacion 7/oct/2026.
  El gateway productivo permanece aislado. No se prueba apertura fisica ni
  entrega real de comandos; no se activan crons globales en la copia de datos.

Pendientes de esta ejecucion: build/upgrade, gate Enterprise, matriz de POS
en ambas sucursales y reporte ejecutivo con evidencias y limites.

## Cierre integral de invariantes, 2026-10-30

**Implementado solo en la rama staging. Sin despliegue, pagos ni reparaciones
en produccion; main permanece en ca0910c. Pendiente QA comercial Enterprise.**

### Alcance y decisiones

- WGS POS `19.0.1.6.10`: cada cotizacion nueva no domiciliada incorpora los
  insumos de calendario firmados (plazo, unidad, corte, alineacion, ancla y
  continuidad). Se verifica que las fechas correspondan a esos insumos antes
  de firmar, al verificar la firma y en la postcondicion. Un mes con tres meses
  de vigencia ya no pasa por coincidir consigo mismo. El upsale conserva
  explicitamente el periodo origen; no se convierte en una nueva vigencia.
- No se cambia RULES_VERSION ni se reescriben compras historicas. Los periodos
  programados ya pagados conservan sus fechas anteriores. Una cotizacion vieja
  aun no cobrada debe actualizarse; los reintentos de pagos ya aplicados siguen
  siendo idempotentes. Domiciliados conserva su cartera como autoridad.
- La aplicacion verifica que el contrato quede confirmado, reconocido como
  suscripcion y en progreso. Solo la cobranza de una cartera activa conserva
  la excepcion del estado nativo historico. Una renovacion aplicada sale del
  estado nativo de renovacion; un cambio futuro no adelanta sus beneficios.
- Los cambios pagados guardan su contrato de activacion. Editar los participantes
  actuales no cambia los participantes comprados para la vigencia futura, ni
  permite cambiar precio, titular, empresa, plan, plazo o cuotas. Se comparan
  huellas canonicas para soportar el roundtrip JSON de tuplas y numeros.
- Una cola anterior sin ese contrato se enriquece antes de una edicion de
  participantes, bajo los mismos locks y solo si su revision aun coincide.
  Una cola historica ya divergente no se normaliza a ciegas. Los fallos mantienen
  recuperacion automatica con backoff de 15 minutos a 6 horas, no un estado
  terminal nuevo de revision.
- La reinscripcion del titular tambien comprueba otras membresias activas o
  futuras. Dos altas nuevas incompatibles se rechazan tanto en preflight como
  antes de procesar el pago nativo, no despues de aplicar la primera linea.
- WGS base `19.0.1.1.60`: la proyeccion de acceso devuelve un resultado
  comprobado por persona (estado, ID, sitios y horario). Falta de sitios o
  proyeccion incompleta conserva el pendiente; no se habilita sin derecho ni
  se vuelve a aplicar/cobrar la venta. Bloqueos y altas futuras siguen sin acceso.
- Access Control API `19.0.2.0.86`: la reserva de identidades versiona una fila
  tecnica dentro de la transaccion Odoo. Un snapshot concurrente antiguo provoca
  SerializationFailure y deja que Odoo reintente; no basta un advisory lock.
  La consulta SQL de IDs hace flush previo de global_user_id.
- Los tests ORM detectaron que Odoo Integer persiste False como 0, incompatible
  con las restricciones anteriores al liberar un ID. El upgrade retira UNIQUE
  global y crea un indice unico solo para IDs positivos; permite 0/NULL no
  asignados y exige ID positivo para personas activas. No renumera personas,
  borra historial ni cambia el protocolo/comandos SpeedFace.
- El resumen y el filtro sin suscripcion ahora clasifican solo contactos con
  historial local o acceso fisico relevante mediante dominios EXISTS y lotes
  por ID. Los restantes se cuentan como none sin recorrer todas sus fichas.
- Se registra el test de bloqueo de factura que faltaba en tests/__init__.py.
  Un gate comprueba que todos los tests ORM de los tres addons esten importados.
- Sin cambios de Payroll, importador bancario, logs horarios de acceso, crons
  nativos, dispositivos productivos ni outputs/. Los ajustes a los tests de
  controlador simulan request.env y comprueban prioridades por recordset;
  no cambian codigo productivo del parser de eventos.

### Verificacion ejecutada y limites

- 117 pruebas Python de suscripciones y 15 de calendario/contratos de fuente:
  aprobadas. El grupo PostgreSQL se omite en ese comando sin DSN deliberado,
  y se ejecuta por separado contra una base local desechable.
- 27 pruebas JavaScript: aprobadas, incluido el transporte del calendario
  firmado sin perder sus insumos al restaurar el ticket.
- 2 pruebas reales PostgreSQL 16 con dos conexiones Repeatable Read: aprobadas
  (snapshot concurrente rechazado, nueva transaccion usa otro ID, rollback
  libera identidad y lock). Ejecutan los cuerpos reales del asignador/SQL,
  no el bucle completo de reintentos del servicio Odoo.
- 44 tests ORM de Access Control API en Odoo 19 Community: aprobados. Tambien
  se probo instalar la version anterior, actualizar a esta y conservar una
  identidad preexistente 9900. La prueba no conecta con staging ni produccion.
- 67 tests ORM comerciales de WGS preparados, incluidos los nuevos casos de
  calendario incorrecto, estado cerrado, participantes actuales vs futuros,
  cola anterior, acceso silencioso, otra membresia, doble alta y directorio.
  **No ejecutados**: el runtime local no contiene sale_subscription Enterprise.
  El gate no los presenta como aprobados por pasar las pruebas aisladas.
- Logs locales: /tmp/wgs-integral-{python,calendar,js,isolated-run,upgrade-run}.log.
  Evidencia ORM/upgrade: /var/folders/g4/fxd70d8n40d5mp33wn_z0gr80000gn/T/wgs-isolated.BCTmDB/.

### Repeticion y siguiente paso en staging

1. Local: python -m unittest discover -s tests/standalone -p 'test_subscription*.py';
   PYTHONPATH=tests/standalone python -m unittest test_monthly_cutoff test_source_contracts;
   node --test tests/standalone/subscription*.test.mjs.
2. Aislado: WGS_RUN_ISOLATED=1 bash tests/run_wgs_isolated.sh. Crea un PostgreSQL
   desechable en red Docker interna sin publicar puertos; monta solo addons/tests
   necesarios como lectura y elimina contenedores/red al terminar. Nunca recibe
   un DSN remoto. WGS_BASELINE_ACCESS_ADDON permite repetir el upgrade anterior.
3. Gate Enterprise: agregar WGS_ENTERPRISE_ADDONS con una copia licenciada de
   addons Odoo 19 y WGS_REQUIRE_COMMERCIAL_ORM=1 al comando anterior. Sin esa copia
   el gate informa NOT RUN y, si se exige, termina con error; no simula el addon.
4. Antes del QA por navegador, build y upgrade en staging, en este orden:
   access_control_api 19.0.2.0.86, witann_group_subscriptions 19.0.1.1.60,
   witann_group_subscriptions_pos 19.0.1.6.10. No basta actualizar solo POS.
5. Probar alta mensual, dia -> mensual, semestre -> mensual, cambio futuro
   despues de editar participantes, cola de dos cambios, domiciliado con plan
   nativo distinto, descuento 100%, bloqueo/futuro sin acceso, reembolso total,
   restauracion/reintento del ticket y conteos manual/multisede/sin suscripcion.
   No repetir cobros viejos para actualizar una cotizacion; no borrar pendientes.
6. No liberar a main ni produccion hasta completar el QA comercial y obtener
   autorizacion del usuario. El runner de Community no sustituye esas pruebas.

## Cobranza domiciliada con plan nativo historico, 2026-10-30

**Correccion WGS POS `19.0.1.6.9` validada en staging y liberada a produccion
con autorizacion el 30/oct/2026. Sin aplicar pagos productivos.**

- La auditoria del 28/oct detecto 52 carteras cuyo plan difiere de la venta
  nativa, 50 de ellas dentro de plazo y con mensualidades por cobrar. Jafet
  Ibraim Rodriguez Franco / S01184 es uno de estos casos: cartera DOMICILIADOS
  ED, venta historica MENSUALIDAD ED. El arreglo 1.6.8 de precio no cubria el
  rechazo posterior de esta diferencia de plan.
- Primero se reprodujo el mensaje exacto de produccion mediante los cuerpos
  reales de cotizacion, preflight y postcondicion, sin conectar esos tests a
  Odoo. Casos SM/ED y planes nativos mensual/anual/diario fallaban antes.
- La cobranza de una cartera existente tiene ahora una postcondicion propia:
  valida plan/precio/moneda/producto contra la cartera, sus cuotas contra el
  pedido/linea pagados, y conserva la huella completa de la venta nativa,
  calendario y pagos no seleccionados. No convierte el plan nativo ni cambia
  precios, participantes, vigencias o pagos historicos para aceptar el cobro.
- No se elimina la comprobacion del producto recurrente. Altas, reinscripciones,
  cambios de paquete y cobranza inicial siguen exigiendo que el plan nativo
  coincida con el contratado. Las cotizaciones obsoletas siguen rechazadas.
- Pruebas negativas conservan el rechazo de un plan de cartera incorrecto y
  de cualquier cambio de plan nativo durante la transaccion. La prueba local
  pendiente de idempotencia del metodo real de pago se conserva y se incluye.
- Reproduccion local de la poblacion auditada: 152/152 representaciones
  aceptadas, incluidas las 50 con plan nativo distinto. Es una comprobacion
  de metodos aislados; no son 152 ventas ni pruebas transaccionales en Odoo.
- 116 pruebas Python y 26 JavaScript aprobadas. Hay 58 tests ORM preparados,
  no ejecutados por falta de base Enterprise desechable. Nuevos casos ORM:
  cobro con plan nativo distinto, rollback si se reescribe durante el cobro,
  y trimestral -> mensual con un mes comprado, no tres.
- La primera clienta fue identificada por el usuario como Lilia Yolanda
  Quezada Lozano. Hay dos contactos homonimos; el contrato es S02451, titular
  1908, El Dorado. Pago 799 el 2/oct/2026, ticket 26247-3-000093 / linea 24207.
  Su cotizacion historica sin firma cobraba mensual, plan 9, pero conservaba
  periodo 3/oct-2/ene. El plan/producto nativo ya eran mensuales; la vigencia
  continuaba hasta 3/ene/2027 por la normalizacion posterior de corte.
- Sin cambios de Payroll, importador bancario, crons o protocolo SpeedFace.
  La correccion de codigo no modifica datos productivos automaticamente.

### QA y correccion puntual autorizada

- Commit de codigo `b8fe2cb`, desplegado primero en CloudPepper en
  staging. Upgrade estandar de WGS POS a 1.6.9; base sin cambios. No se
  modificaron permisos del usuario del navegador para realizar el upgrade.
- Jafet / S01184: venta ficticia por navegador, ticket `263-3-000134`, 549
  con IVA. Octubre (cuota 10) quedo pagado y acceso habilitado; noviembre
  cotiza 549 y no se cobro. Diciembre ya estaba pagado y no se modifico.
- Lectura antes/despues confirma venta nativa, plan 9, linea, fechas, precio,
  plan de cartera 26, plazo y pagos anteriores identicos. Un solo pedido y
  pago nuevos en staging. Pendientes 3058/3065/3119 conservados, 3135 vacio.
  El aviso de impresora no disponible se descarto sin repetir la venta.
- El usuario autorizo corregir completamente el registro de Lilia. Se
  verifico que no hay pagos posteriores, reembolsos ni periodos programados.
  Escritura unica sobre S02451: end_date=3/nov/2026 y next_invoice_date=4/nov.
  Inicio historico/efectivo 3/jul, plan mensual 9, producto, lineas, precios,
  ambos pedidos y pagos permanecen iguales. No se reescribio la evidencia
  del ticket antiguo para ocultar su periodo incorrecto.
- Cotizacion siguiente de Lilia en produccion, sin crear ticket/cobro:
  MENSUALIDAD ED, 799, 4/nov-3/dic/2026, siguiente corte 4/dic.

### Liberacion y verificacion en produccion

- El usuario autorizo liberar la correccion sin aplicar ni recobrar el pago
  de Jafet. Merge fast-forward a main y despliegue de `891626b` por CloudPepper.
  Lectura API y vista de Aplicaciones confirman WGS POS `19.0.1.6.9` tanto
  en codigo como en version instalada, estado instalado. Al detectar el
  upgrade ya completado por el despliegue, no se repitio la actualizacion.
- La cotizacion productiva de Jafet / S01184 devuelve DOMICILIADOS ED,
  549 con IVA, octubre 1-31, cuota 10. No se creo ticket ni se aplico pago.
  Comparacion antes/despues: suscripcion, lineas nativas, cartera, cuotas,
  pedidos POS y pagos identicos; octubre sigue pendiente. Se conservan
  el plan nativo historico 9 y el plan de cartera 26, sin normalizarlos.
- La verificacion final conserva la correccion autorizada de Lilia / S02451:
  vencimiento 3/nov/2026, siguiente factura 4/nov, plan mensual 9. Su proxima
  renovacion cotiza 4/nov-3/dic por 799 con IVA, siguiente corte 4/dic,
  sin crear pedido ni modificar pagos.
- No se desplegaron cambios de Payroll ni del importador bancario. Los 58
  tests ORM siguen pendientes de un runner Enterprise con base desechable;
  las pruebas aisladas y el checkout por navegador no sustituyen esa suite.
- Este cierre de bitacora es documental; no requiere otro build o upgrade.

Evidencia local: `/tmp/wgs-domiciliation-audit-20261028/local-replay-after-1.6.9.json`.
Logs: `/tmp/wgs-20261030-{subscriptions,source-calendar,javascript}.log`.
Resultados: `/tmp/wgs-20261030-plan/{qa-results,lilia-repair-result}.json`.
Verificacion productiva: `/tmp/wgs-20261030-plan/production-release-verified.json`.

## Incidente domiciliados: cartera vs catalogo, 2026-10-28

**Correccion POS `19.0.1.6.8` preparada en staging. Pendiente despliegue/QA.**
Main/produccion sin modificar. No hay reparaciones de datos autorizadas aun.

### Diagnostico de solo lectura

- S02673 / contrato 137 y S02904 / contrato 52: contrato activo de 12 meses,
  producto 1476, plan DOMICILIADOS ED 26, mensualidad base $533.62. Ambas
  lineas nativas tienen cantidad 1, precio $533.62, descuento 0 e IVA 16%:
  $619 finales. No hay que cambiar sus precios ni sus plazos.
- Los calendarios conservan octubre pendiente (secuencias 2 y 6), con los
  meses anteriores pagados. Sus finales forzosos son 31/ago/2027 y
  30/abr/2027. El estado nativo churn no manda sobre la cartera activa.
- Los intentos fallidos firmaron recurrente $533.63 desde el catalogo, pero
  cobraron $533.62 desde la cartera. La postcondicion generica comparo la
  linea nativa con el importe de catalogo y rechazo el centavo de diferencia.
  No es necesario ni correcto falsificar la historia para que coincida.
- Intentos 15417 (cancelado) y 15422 (borrador), recibos 26255-3-000034/35:
  ambos conservan una linea de pago POS de $619, metodo Tarjeta Debito, sin
  cuota de octubre aplicada ni recibo de aplicacion WGS. No se puede asumir
  que un `pos.payment` en borrador/cancelado prueba un cargo bancario real.
- Se solicito confirmacion humana del cobro real y autorizacion para una
  recuperacion sin recobro. No se marco octubre pagado ni se habilito acceso.
- Evidencia acotada fuera del repo: `/tmp/wgs-domiciliation-20261028/production-readonly.json`.
  Solo `read/search_read/fields_get`; no se llamaron cotizaciones productivas
  que puedan activar cambios pendientes. No se registran credenciales aqui.

### Regla y correccion

- Renovar un contrato domiciliado activo es cobranza de su cartera, no una
  nueva venta que pueda tomar tarifa/plan vigente del catalogo. La cotizacion
  usa producto, plan, moneda, mensualidad y cuotas del contrato existente.
- Se firma una revision completa de terminos, calendario, linea nativa y
  pagos existentes. El preflight rechaza cotizaciones antiguas/incoherentes
  antes del cobro, con instruccion de actualizar mensualidades sin recobrar.
- Aplicacion y postcondicion preservan la representacion nativa historica,
  los terminos y todas las cuotas/pagos no seleccionados. Solo se permite
  una unidad de cobranza; las cuotas seleccionadas deben quedar ligadas al
  pedido y linea que las paga. No se relajan altas/reinscripciones/upsales.
- Sin cursores/commits nuevos, migraciones automaticas, cambios a calendarios
  o precios de datos existentes. La cartera sigue determinando el acceso.
- Fixtures ORM ahora computan IVA real en vez de simular importe sin impuesto.
  Tres casos nuevos cubren $533.62/$533.63, IVA $619, churn nativo, historial
  con descuento manual, replay idempotente y rollback posterior al pago.

### Pruebas y gate pendiente

112 pruebas Python y 26 JavaScript aprobadas. Seis tests aislados nuevos
ejecutan pricing y postcondiciones reales; no sustituyen transacciones ORM.
55 tests ORM preparados pero no ejecutados sin base Enterprise desechable.
Logs: `/tmp/wgs-domiciliation-20261028/{python,calendar-source,javascript}.log`.
Falta build/upgrade de staging y comprobacion funcional por navegador antes
de solicitar liberacion o intervencion productiva. No se incluyen cambios
de Payroll, importador bancario ni protocolo SpeedFace.

## H3: historial despues de reembolso, 2026-10-21

**H3 corregido y validado por navegador en staging POS `19.0.1.6.7`.**
Codigo desplegado: `60afffa`. Base sin cambios (`19.0.1.1.59`).
No se ha autorizado ni realizado merge a main.

El QA del 20/oct sobre `5d322fc` verifico H1 (primera prueba gratis ED/SM,
bloqueo de CURP repetida incluso entre sedes) y H2 (contratos independientes
de titular/participante, renovacion y reembolso aislados). Fueron ocho
operaciones ficticias: siete ventas y una devolucion. El nuevo hallazgo H3:
S03632 seguia cancelada y con pagos nativos, pero el directorio la omitia y
permitia cotizar una alta nueva. No se confirmo esa alta.

### Correccion y limites

- Odoo limpia `is_subscription/subscription_state` al cancelar. Una sola
  regla de identidad reconoce ademas el contrato cancelado con lineas
  recurrentes y compras positivas POS pagadas aplicadas a ese contrato.
- Relacion inversa `wgs_pos_application_line_ids` sobre el destino real
  `wgs_sale_order_id`, no sobre el origen del participante. Aprovecha los
  enlaces existentes; no necesita reescribir historicos ni hacer backfill.
- Directorio, detalle y validaciones comerciales incluyen las canceladas
  mediante un dominio compartido `any`/EXISTS de pagos positivos. No se
  cargan todas las cotizaciones canceladas para buscar esa evidencia.
- La cancelacion de venta prevalece sobre etiquetas, fechas futuras o un
  contrato domiciliado desactualizado: sin acceso, Renovar ni Cambiar plan;
  se permite Reinscribir, nunca Nueva suscripcion por perdida de historial.
- Reinscribir una venta nativa cancelada crea un contrato confirmado nuevo,
  incluso para el mismo titular. Se conserva procedencia y se verifica que
  el origen no cambio. No se reactiva una venta reembolsada ni se mezclan
  pagos. Otro contrato vigente/futuro impide repetir esa reinscripcion.
- El titular de una venta confirmada cerrada por vencimiento conserva el
  flujo existente. Los participantes siguen comprando contratos propios.
- No se modifican main, produccion, importador bancario, Payroll POS,
  calendario, crons ni protocolo SpeedFace. Los commits Payroll existentes
  en staging se conservan sin editar.

### Verificacion local

106 tests Python y 26 JavaScript aprobados; siete nuevos tests aislados de
H3 ejecutan cuerpos de metodos de produccion. Dos nuevos tests ORM cubren
directorio individual/lote, bloqueo de alta, reinscripcion, conservacion de
pagos y rechazo de cotizaciones canceladas sin compra. Total: 52 tests ORM
preparados, no ejecutados por falta de runner/base desechable. No sustituir
ese requisito con ejecuciones sobre la base operativa de staging.

Logs: `/tmp/wgs-qa-20261021-h3/{python,source-calendar,javascript}.log`.
El Python del sistema no tenia `dateutil`; las ejecuciones aprobadas usan
el runtime Python incluido en Codex. `git diff --check` sin errores.

### Resultado por navegador: 2026-10-21

CloudPepper mostro `60afffa451cbfeb7699321e8a4467c189d5899af` como commit
instalado del repositorio staging. Se actualizo la lista de aplicaciones y
exclusivamente WGS POS; Aplicaciones confirmo instalada/disponible `19.0.1.6.7`.
No se actualizo Enterprise, Payroll, importador bancario ni produccion.
No se ejecuto la funcion CloudPepper Refresh Staging from Production; su
dialogo se cancelo sin copiar/restaurar la base de produccion.

Se probo sobre el contacto ficticio existente `QA WGS 20261020 R6 Miembro`
en El Dorado, sin reescribir el fixture que habia fallado:

| Caso | Resultado observado |
| --- | --- |
| Recuperar S03632 reembolsada antes del upgrade | Cancelada visible, sin acceso, con Reinscribir; no Nueva suscripcion ni Renovar. No backfill/manual write. |
| Reinscripcion desde S03632 | Recibo `263-3-000129`, $799; contrato nuevo S03635 confirmado, MENSUALIDAD ED, 21/oct-21/nov/2026; una persona activa. |
| Preservar origen S03632 | Cancelado, mismo titular, plan y fin 20/dic; pagos positivos `000124` y `000126` por $799 cada uno siguen ligados solo al origen. |
| Reembolso total de compra nueva | Recibo `263-3-000130`, -$799; S03635 cancelada y acceso retirado. |
| Recarga normal despues de devolver | S03635 sigue visible como Cancelada, no Sin suscripcion; Reinscribir disponible y alta nueva ausente. |
| Segunda reinscripcion desde S03635 | Recibo `263-3-000131`, $799; S03636 nuevo confirmado y con acceso, 21/oct-21/nov/2026. Origen nativo `Reinscripcion desde S03635`. |
| Aislamiento del contrato devuelto | S03635 sigue cancelado, origen `Reinscripcion desde S03632`, periodo conservado y unico pago positivo `000129`; no recibe el `000131`. |
| Control de titular original | S03631 sigue en progreso, acceso activo, 20/oct-20/nov/2026, titular/participante propio y pagos `000123` ($1,398.99) y `000125` ($799). |
| Control de renovacion posterior | Solo cotizacion de S03636: $799, 22/nov-21/dic/2026. Cancelada sin agregar/cobrar, conserva corte 21. |

**Tres operaciones confirmadas: dos ventas ficticias y una devolucion.**
No se duplicaron cobros, no se publicaron/timbraron facturas, no se aplicaron
accesos manuales ni se borraron contactos/tickets/cache. Pendientes previos
3058, 3065 y 3119 intactos; se termino con 3132 vacio. El aviso de impresora
no disponible es del entorno: continuar sin imprimir, nunca repetir la venta.

El detalle mantiene su regla previa de mostrar el contrato comercial de
mayor prioridad/mas reciente, no todas las tarjetas antiguas a la vez. La
cancelada vuelve a ser operable cuando no hay otra activa; los contratos y
pagos completos se verificaron en las vistas nativas de Ventas/POS.

**Sin nuevos fallos comerciales observados en este alcance.** No es una
reejecucion de toda la matriz del refactor: H1/H2 de 20/oct y sus pruebas
previas se conservan como evidencia separada. Los 52 tests ORM, concurrencia
real, rollback PostgreSQL y entrega fisica SpeedFace siguen sin ejecutarse.

Capturas y estado estructurado:
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-staging-qa-60afffa/`.
Main y origin/main permanecen en `df4e525`.

## Correccion de H1 y H2: 2026-10-20

**Candidato en staging, pendiente build/upgrade y repeticion por navegador.**
No aprobado para main. POS sube a `19.0.1.6.6`; base se conserva en
`19.0.1.1.59`. El QA de `34db870` documentado abajo es evidencia del build
anterior, no una aprobacion de estas correcciones.

### Limites transaccionales y de identidad

- H1: la elegibilidad publica y la aplicacion comparten la misma regla. Solo
  el metodo privado de checkout recibe el registro servidor de la linea
  pagada que se aplica; verifica orden, cliente, producto, cantidad positiva
  y estado pagado. Excluye exclusivamente esa linea, nunca todo el ticket.
  No se expone una excepcion mediante RPC, payload del navegador o contexto.
- Una CURP de prueba usada se captura en `pos.order.line.wgs_free_trial_curp`,
  con `UNIQUE` PostgreSQL, en la misma transaccion del pago y la membresia.
  La restriccion arbitra usos concurrentes incluso con contactos diferentes.
  Un fallo comercial revierte la captura; reembolso, cambios posteriores de
  CURP o catalogo y replay no liberan el uso. Se mantienen las consultas de
  evidencia legacy, con `search(limit=1)` en lugar de contar todos los usos.
  Antes de cobrar se rechazan dos lineas/unidades de prueba en un ticket;
  el backend repite la validacion al aplicar.
- H2: si compra el titular, se conserva la ruta de reinscripcion existente.
  Si compra un participante del origen cerrado, se crea una suscripcion
  nativa independiente por la ruta compartida de creacion, usando la misma
  cotizacion firmada, plan, precio recurrente y vigencia contratada. Se crea
  un contrato domiciliado propio si corresponde, sin reciclar cuotas ajenas.
- `sale.order.wgs_reenrollment_source_id` y el origen del recibo conservan la
  procedencia del participante. No son una sustitucion por upsale. El origen
  mantiene titular, participantes, producto, plan, fechas, estado y pagos.
  Una postcondicion compara su revision tomada ANTES de aplicar: una
  reasignacion accidental no puede desactivar la comprobacion cambiando el
  propio titular que se usa para decidirla.
- El destinatario aplicado (`wgs_sale_order_id`) manda al consultar pagos y
  devoluciones; `wgs_subscription_source_id` solo representa procedencia.
  Una nueva compra del participante no se agrega a los cobros reembolsables
  del anterior titular ni un reembolso suyo cancela el contrato anterior.
- Se rechaza un comprador ajeno al origen y una nueva reinscripcion desde
  ese mismo origen si el participante ya compro otra membresia vigente o
  futura. La version de fila del comprador, ya utilizada para altas, se usa
  tambien para reinscripciones para forzar retry con snapshot fresco frente
  a dos workers. Los reintentos aplicados conservan su recibo y no crean otro
  contrato. No hay nuevos cursores, commits, threads ni colas externas.

No se reparan ni reescriben automaticamente contratos historicos o fixtures
del QA anterior. Se conservan sus evidencias. Sin cambios a main, importador
bancario, reglas de calendario ni protocolo SpeedFace.

### Verificacion local

- **99 tests Python y 26 JavaScript aprobados**, incluidos 19 nuevos tests
  aislados que ejecutan los metodos de produccion. No sustituyen el ORM.
- **50 tests ORM comerciales preparados, no ejecutados**: cinco nuevos
  escenarios integrados cubren primera prueba/replay/reembolso, unicidad y
  rollback de captura, participante con renovacion y reembolso aislados,
  domiciliacion propia y comprador ajeno. El caso CURP requiere el campo
  configurado en produccion; se omite expresamente si no esta instalado en
  la base desechable. Sigue faltando runner Enterprise/PostgreSQL desechable.
- Logs: `/tmp/wgs-qa-20261020-h1-h2/python.log` y
  `/tmp/wgs-qa-20261020-h1-h2/javascript.log`. `git diff --check` sin errores.

### Repeticion por navegador pendiente de despliegue

El usuario realiza el build y los upgrades. Se requiere actualizar
`witann_group_subscriptions_pos` a `19.0.1.6.6` y recargar el POS conservando
almacenamiento y pendientes. No repetir las ventas fallidas anteriores ni
declarar aprobada la correccion probando sobre `19.0.1.6.5`.

1. ED y SM: contacto QA nuevo con CURP ficticia unica, primera prueba gratis
   pagada por cero, un solo dia y acceso; verificar recibo y suscripcion.
2. Bloquear otro uso de la misma CURP, incluido despues de reembolso/cambio
   del dato en contactos QA. Control: WELLHUB/TOTALPASS siguen renovables.
3. Pareja QA vencida, reinscribir al participante en individual: cliente,
   precio normal, plan, vigencia y acceso propios; suscripcion distinta.
   Titular anterior conserva contrato, participantes y recibos historicos,
   sin opcion de Nueva suscripcion. No modifica su vigencia.
4. Recarga antes de cobrar, renovacion del nuevo titular y reembolso total:
   sin traspaso del origen ni cobro repetido. Control de reinscripcion del
   titular original por la ruta existente.
5. No sustituir por UI las pruebas pendientes de dos transacciones realmente
   concurrentes, rollback PostgreSQL o entrega fisica al SpeedFace aislado.

## Repeticion por navegador del build 34db870: 2026-10-20

**NO APROBADO para main.** Build y upgrades confirmados por el usuario y
versiones verificadas en Aplicaciones: base `19.0.1.1.59`, POS `19.0.1.6.5`.
Se recargo el POS conservando almacenamiento y tickets pendientes. Se probaron
El Dorado (configuracion 3) y Santa Monica (configuracion 8), exclusivamente en
`staging-portal.spinbike.mx`, con contactos sinteticos QA. No se modifico codigo
funcional, catalogos, produccion, importador bancario ni protocolo SpeedFace.
Se continuaron las pruebas independientes despues de encontrar fallos.

### Resultado ejecutivo

- **34 operaciones confirmadas: 32 ventas y dos devoluciones**. Las ventas
  incluyen importes cero, descuentos autorizados y anticipos. No se cuentan
  como exitosos los intentos gratuitos fallidos ni los borradores sin validar.
- **Dos hallazgos de severidad alta**: primer uso de prueba gratis rechazado
  en ambas sucursales; transferencia del contrato historico al reinscribir a
  un participante como titular, dejando al titular anterior sin historial
  visible y con opcion de Nueva suscripcion.
- Los fallos del build anterior de diario, cotizacion S03615, recarga del
  cliente, upsale mismo dia, centavo de IVA y cierre domiciliado explicito no
  reaparecieron en los escenarios efectivamente ejecutados abajo.
- **80 tests Python y 26 JavaScript repetidos: todos aprobados.** Estos tests
  aislados NO detectaron los dos hallazgos de integracion observados. Logs:
  `/tmp/wgs-qa-20261020/python-retest.log` y
  `/tmp/wgs-qa-20261020/javascript-retest.log`.
- **45 tests ORM NO ejecutados**, por falta de runner y base desechable,
  confirmada previamente por el usuario. No se ejecutaron contra la base
  operativa para sustituir ese requisito.
- Anualidad nueva: tras autorizacion explicita del usuario se confirmo el
  pago ficticio de $7,200 en staging. Recibo `263-3-000121`, S03629,
  ANUALIDAD ED, 20/oct/2026-19/oct/2027 y acceso activo. Captura60.

### Hallazgos altos

**H1. La primera prueba gratuita se considera uso previo de si misma.**

Reproducido con dos contactos nuevos e identificadores ficticios distintos:
`QA WGS 20261020 SM Flujo` (inicio 20/sep) y
`QA WGS 20261020 PruebaHoy` (inicio 20/oct). Alta y cotizacion admitidas,
pero al validar aparece: "La CURP ... ya utilizo previamente el dia de prueba
gratis. Solo se permite una vez en la vida." El segundo caso descarta que el
fallo dependa de la retroactividad o de Santa Monica. WELLHUB/TOTALPASS de
precio cero si se vendieron y renovaron correctamente.

Cadena de codigo que explica la reproduccion:

- `witann_group_subscriptions_pos/models/pos_order.py:1965`: el procesamiento
  nativo precede a la aplicacion WGS en la misma transaccion.
- `witann_group_subscriptions_pos/models/pos_order.py:1972` llama
  `_wgs_sync_subscription_sales`.
- `witann_group_subscriptions_pos/models/subscription_operation.py:393`
  procesa ordenes ya `paid/done/invoiced`; en la linea 430 repite elegibilidad.
- `witann_group_subscriptions_pos/models/pos_order.py:682` consulta el uso de
  prueba gratis. La busqueda de POS en la linea 865 incluye los pedidos no
  draft/cancel y no excluye la orden/linea que se esta aplicando. La propia
  primera venta ya cumple ese dominio. La lectura anterior al cobro en
  `subscription_operation.py:244` no presenta esa misma situacion.

No se observo contrato aplicado para el primer contacto en el listado nativo
filtrado por **Cliente** ni en su directorio POS tras el error. No se interpreta
el cambio automatico a ticket vacio como pago exitoso. Se conservaron los
intentos locales 7050 / `267-8-000050` y 3119 / `263-3-000119`, sin reintentar
ni borrar cache. Capturas 43, 55 y 56. No se verifico por SQL la totalidad de
los efectos de rollback.

Correccion propuesta, **no aplicada**: separar elegibilidad previa y aplicacion
del primer uso dentro de la misma frontera transaccional; excluir solamente
el propio evento identificado de la consulta de usos anteriores, sin permitir
otro uso real, duplicados en el mismo ticket ni carreras entre dos ventas.
Agregar integracion de primera venta, repeticion, replay y concurrencia.

**H2. Reinscribir un participante cambia el propietario del contrato historico.**

Se preparo una pareja cerrada en S03611: titular
`QA WGS 20261019 Descuento`, participante `QA WGS 20261019 Pareja`.
Desde la ficha del participante se reinscribio TODO INCLUIDO individual por
$799. Ticket, recarga, pago y acceso individual quedaron a nombre del
participante, pero el recibo 000118 reutiliza **S03611**, no un contrato
independiente. Backend confirma que S03611 ahora pertenece a Pareja.
El antiguo titular aparece **Sin suscripcion**, sin suscripciones relacionadas
y con **Nueva suscripcion**, pese a sus pagos anteriores. Capturas 51-54.

La causa es explicita en
`witann_group_subscriptions_pos/models/pos_order.py:2739`: se escribe el
`partner_id` del origen cuando es diferente al comprador, y se reutiliza ese
origen. La busqueda de historial en la linea 3729 solo resuelve por titular y
participantes actuales; despues de sustituir ambos deja de encontrar al
titular anterior. No se borraron sus tickets anteriores: el fallo demostrado
es el traspaso de identidad del contrato y la perdida del historial visible,
no una desaparicion de los pagos POS.

Correccion propuesta, **no aplicada**: mantener identidad/titularidad del
contrato historico cuando cambia el comprador. Crear una etapa/contrato
independiente vinculada al origen para el antiguo participante, manteniendo
pagos y referencias historicas. Directorio, bloqueo de alta nueva y consultas
deben consultar participacion historica, no solo relaciones actuales. Probar
tambien que renovar/reembolsar la nueva membresia no modifique al otro socio.

### Matriz efectivamente repetida

| Grupo | Resultado observado en este build | Limite |
| --- | --- | --- |
| S03615 vencida antes del cron | Reinscripcion cotiza $799, paga y queda 20/oct-20/nov con acceso | Sin factura ni cierre manual para desbloquear |
| Diario hoy y pasado | DAY PASS pagado, fechas de un dia, acceso hoy/no acceso historico | Siguiente factura vacia comprobada en listado nativo S03619 |
| Renovacion diaria | $99.99, dia siguiente correcto, sin error de fecha ausente | No se espero al cambio real de dia |
| Diario -> mensual | ED y SM: $799, MENSUALIDAD de la empresa, hasta 20/nov, acceso activo | Inicio historico del contrato se conserva en renovacion; periodo cobrado desde 20/oct |
| Diario vigente -> mensual futuro | Cobro confirmado y programacion 22/oct-22/nov; conserva diario actual | Activacion futura no ejecutada |
| Semestre -> mensual | $799, 20/abr-20/may/2027 programado; semestre hasta 19/abr intacto | No se simulo abril cambiando fechas o reloj |
| Corte mensual 29/30/31 | Tres cotizaciones enero -> 28/feb; corte31 futuro comprado sin acceso | Recuperacion del corte en marzo pendiente ORM/avance temporal |
| Upsale mismo dia | Modal y ticket $600; dos integrantes activos; origen nativo terminal hasta 20/nov, sin fecha invertida | Upsale de un ciclo con dias ya transcurridos no repetido |
| Renovaciones futuras encadenadas | Dos periodos consecutivos de S03621, 21/nov-20/dic y 21/dic-20/ene | No se ejecutaron sus activaciones; posteriormente cancelados por refund |
| Solo -> pareja futura SM | $1,398.99; 21/nov-20/dic; titular actual conserva un acceso | Participante sigue sin acceso antes del inicio |
| Reinscribir -> TRIO | Selector, tres personas activas y precio $1,899 correctos | Fixture cerrada explicitamente con factura QA anterior |
| TRIO cerrado -> individual | $799, solo titular y una persona activa | No conserva integrantes antiguos |
| Participante -> titular | Pago/cliente/acceso propio funcionan tras recarga | **Falla aislamiento historico, H2** |
| Cierre domiciliado explicito | Sin acceso y Reinscribir disponible | Se reutilizo el unico borrador contable autorizado de S03611; no se crearon mas |
| Nuevo ciclo DOM tras cierre | Desde 20/oct, primer proporcional $239.62, meses1+12 $858.63; posterior anticipo nov-dic $1,238.02 | Anterior ciclo no se convierte en nuevas cuotas; conservacion completa de cuotas historicas pendiente inspeccion ORM |
| DOM febrero, primer mes solamente | 15-28/feb $309.50; plazo hasta 31/ene/2027; sin acceso con adeudos | Resumen proporcional ya no muestra el fin anual |
| Seleccion DOM | 1; 1+12; marcar3 incluye2; quitar2 retira3; fechas reales e IVA | Seleccion inicial1-3 comprobada en cotizacion, no otro pago distinto |
| DOM abono/regularizacion | Mar-abr pagados sin reactivar; may-oct pagados reactivan acceso | No duplica meses previos |
| DOM anticipos/liquidacion | Nov-ene $1,857.03; Renovar deshabilitado al pagar las doce cuotas | No simula terminacion real del plazo |
| Descuentos | 50% en semestre,100% en renovacion; siguiente cotizacion vuelve a normal y se cobra $799 | No se modificaron posiciones fiscales para fabricar otra combinacion de IVA |
| Recarga de borradores | Alta diaria nueva, reinscripcion, renovacion ED y pareja futura SM pagan sin recuperar manualmente cliente | UUID de todas las lineas no exportado; no equivale a prueba de replay |
| Cliente distinto | Preflight rechaza antes de aplicar; restaurado correcto y cobrado una sola vez en000098 | El usuario ayudo a cerrar la alerta nativa; no es fallo comercial |
| WELLHUB/TOTALPASS | Altas y renovaciones de monto cero confirmadas | TOTALPASS vencido renueva hoy y no se considera prueba gratis |
| Prueba gratis | **Primera venta falla en ED y SM, H1** | No se declara probada venta ni regla de segundo uso exitoso |
| Refund parcial | Rechazo antes de registrar devolucion por cantidad0.5 | No se ha ejecutado ataque directo a API ni suite ORM |
| Refund total | -$600, destino Cancelado nativo, titular/participante sin acceso, origen sigue cerrado | UI ya no muestra cambios futuros; falta comprobar cola durable y no activacion por cron |
| Segundo refund | Cantidad reembolsada1.00; no permite seleccionar/devolver de nuevo | Comprobacion UI, no carrera concurrente |
| Producto ordinario | Agua $17 y devolucion -$17 confirmadas sin flujo de membresia | Exclusivamente productos QA en staging |
| Quincena | QUINCENA ED de2semanas,20/oct-2/nov,$450,un acceso | No se redefine como quince dias ni mensual |
| Anualidad nueva | $7,200 pagados ficticiamente; S03629, ANUALIDAD ED,20/oct/2026-19/oct/2027,una persona activa en ED y SM | Sin entrega fisica SpeedFace; venta autorizada expresamente por el usuario |
| Resincronizar | Exito, una persona activa antes/despues, cooldown visible | No prueba cron por lotes, RSS ni dispositivo fisico |
| Restricciones | Factura deshabilitada en Pago y Ordenes; Informacion deshabilitada en Acciones | No se intentaron permisos administrativos fuera del POS |
| Empresas | Catalogo/plan/acceso ED y SM correspondientes; pareja futura SM preserva beneficios actuales | No se repitio cada combinacion de toda la matriz en ambas empresas |

La tarjeta seleccionada pendiente DOM se vio blanca con borde, mientras la
pagada se vio sombreada y etiquetada Pagada. No se confundio un checkbox
obligatorio con un pago ya realizado. Captura21 inspeccionada visualmente.

### Operaciones confirmadas de esta sesion

Todas son del **20/octubre/2026**. ED usa prefijo `263-3-`, SM `267-8-`.
Hay referencias historicas repetidas en esta copia: identificar siempre por
fecha, cliente, monto y empresa, no solo por el contador visible del ticket.

| Sede / contador | Contrato | Operacion | Total con IVA |
| --- | --- | --- | ---: |
| ED000090 | S03615 | Reinscribir mensual | 799.00 |
| ED000091 | S03619 | DAY PASS hoy | 99.99 |
| ED000092 | S03619 | Renovar diario | 99.99 |
| ED000093 | S03619 | Mensual futuro despues del diario | 799.00 |
| ED000094 | S03620 | DAY PASS historico | 99.99 |
| ED000095 | S03620 | Renovar diario vencido a mensual | 799.00 |
| ED000096 | S03621 | Upsale mismo dia a pareja | 600.00 |
| ED000097 | S03621 | Individual futuro, descuento100% | 0.00 |
| ED000098 | S03621 | Siguiente mensual sin descuento heredado | 799.00 |
| ED000099 | S03611 | Nuevo ciclo DOM, meses1+12 | 858.63 |
| ED000100 | S03611 | DOM anticipar nov-dic | 1238.02 |
| ED000101 | S03622 | DOM desde15/feb, solo proporcional | 309.50 |
| ED000102 | S03622 | DOM abonar mar-abr | 1238.02 |
| ED000103 | S03622 | DOM liquidar may-oct | 3714.06 |
| ED000104 | S03622 | DOM adelantar nov-ene | 1857.03 |
| ED000105 | S03623 | Alta semestre, descuento50% | 2049.50 |
| ED000106 | S03623 | Renovar semestre a mensual futuro | 799.00 |
| ED000107 | S03624 | Alta futura31/ene-28/feb | 799.00 |
| ED000108 | S03625 | Alta WELLHUB | 0.00 |
| ED000109 | S03625 | Renovar WELLHUB | 0.00 |
| ED000110 | S03626 | Alta TOTALPASS retroactivo | 0.00 |
| ED000111 | S03626 | Renovar TOTALPASS para hoy | 0.00 |
| ED000112 | S03621 | Refund total de000096 | -600.00 |
| ED000113 | Sin suscripcion | Agua | 17.00 |
| ED000114 | Sin suscripcion | Refund de agua000113 | -17.00 |
| SM000051 | S03627 | DAY PASS historico | 99.99 |
| SM000052 | S03627 | Renovar diario a mensual | 799.00 |
| SM000053 | S03627 | Pareja futura, borrador recargado | 1398.99 |
| ED000115 | S03611 | Reinscribir TRIO | 1899.00 |
| ED000116 | S03611 | Reinscribir TRIO a individual | 799.00 |
| ED000117 | S03611 | Reinscribir pareja de control | 1398.99 |
| ED000118 | S03611 | Participante a titular: reproduce H2 | 799.00 |
| ED000120 | S03628 | Alta quincenal | 450.00 |
| ED000121 | S03629 | Alta anual, pago ficticio autorizado | 7200.00 |

### Pendientes y limites no sustituidos por pruebas aisladas

- Corregir H1/H2 de manera integrada y repetir sus escenarios, incluidos
  titular anterior, participante, pagos historicos, reembolso y nueva alta.
- Ejecutar45 tests ORM Enterprise/PostgreSQL en base desechable. Sin SSH/runner
  disponible no se aprobaron crons, locks ni concurrencia con dos workers.
- Activacion futura real y retrasada, recuperacion de estados heredados,
  excepcion transitoria de acceso/reintento, reenvio por perdida de respuesta,
  dos altas simultaneas y dos renovaciones sobre la misma revision.
- Ultimo segundo del dia, primer segundo del dia y conversiones reales a las
  18:00/medianoche; no se cambio el reloj del servidor. Acceso vigente hoy o
  programado no prueba por si solo esas fronteras temporales.
- Nuevo ciclo de domiciliado legacy sintetico y proporcional de alineados
  no domiciliados: no se fabricaron cambios de catalogo ni se utilizaron
  clientes reales para suplir fixtures. Upsale con dias transcurridos, otra
  posicion fiscal y todas las combinaciones de plazos no se repitieron.
- No se ejecutaron crons globales sobre clientes copiados. Auditoria historica
  masiva/dry_run y alteracion intencional de origen antes de activar no se
  ejercitaron. La ausencia de review en ventas nuevas observadas no prueba
  que cualquier review historico se recupere correctamente.
- No se probo entrega al SpeedFace: el aislamiento de staging fue confirmado
  por el usuario. Indicador verde solo demuestra proyeccion en Odoo.

### Residuos QA, seguridad y evidencias

Los tickets previos **3058/000058** y **3065/000065** siguen intactos.
Se conservaron los dos intentos gratuitos fallidos. El borrador QA de reembolso
parcial fue descartado despues del rechazo, sin registrar pago, para realizar
el reembolso total; no se eliminaron ventas, cuotas ni recibos de aplicacion.
No se borraron datos locales para ocultar fallos. El usuario cerro una alerta
nativa de cliente incorrecto que bloqueaba el control de esa pestaña; las
comprobaciones independientes de backend continuaron mientras tanto.

Se abrio una sesion QA en Santa Monica con saldo ficticio0 y nota explicita
de pruebas sin efectivo real. No se cerro ni publico su contabilidad. El unico
borrador contable QA de $1 autorizado anteriormente para S03611 no se publico,
timbro, envio ni pago; se reutilizo para cierres controlados. S03611 queda
traspasado al participante, evidencia de H2, no reparado silenciosamente.

La impresion automatica sin impresora produjo avisos tardios en ambas cajas.
Se eligio Continuar sin reintentar cobros ni alterar configuracion global.
El recibo anterior permanece en el DOM de impresion aunque la pantalla actual
sea otro ticket: el cobro anual se detuvo inicialmente tras un bloqueo de
seguridad por esa interpretacion; producto/cliente/monto actuales fueron
verificados tambien visualmente. Tras autorizacion explicita del usuario se
confirmo una sola vez el ticket3121, por $7,200 ficticios, para
`QA WGS 20261020 Anual`, exclusivamente en staging. El recibo000121 y el
directorio confirmaron S03629 y acceso activo. No se evadio ese bloqueo.

60 capturas, estados finales QA y `estado-pruebas.json`, separados del QA del build anterior:
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-staging-qa-20261020/`.
Sin PIN ni claves guardados intencionalmente. Sugeridas para inspeccion: 04
(reinscripcion),14(cierre upsale),23(proporcional),27(reactivacion),43/56(H1),
45(SM mensual),48/50(TRIO e individual),52-54(H2),60(anualidad aplicada).

No hubo commit/push/merge ni modificaciones a main durante esta validacion.
El codigo evaluado sigue en `34db870`; main conserva `df4e525`.

## Correccion integral de hallazgos QA: 2026-10-20

Estado al entregar el commit, antes del QA registrado arriba: **candidato de staging; pendiente build/upgrades y repeticion por
navegador**. No aprobado para main. El usuario confirmo que aplicara el build y
ambos upgrades; no se sustituye esa comprobacion con ventas sobre el build viejo.
Versiones nuevas: base `19.0.1.1.59`, POS `19.0.1.6.5`.
Solo WGS/POS, sus pruebas y esta bitacora; sin cambios a produccion, importador
bancario ni reglas/protocolo de SpeedFace. No hay reparacion automatica masiva
de los datos historicos ni de las fixtures QA anteriores.

### Fronteras compartidas

- `_wgs_subscription_operation_policy_for_pos` decide Renovar/Reinscribir/
  Cambiar Plan para directorio, ficha, cotizacion y manejadores de pago.
  Superar la gracia permite reinscribir aunque el cron no haya cambiado aun el
  estado nativo. Un contrato futuro, sustituido o cerrado manualmente conserva
  sus restricciones. Directorio resuelve sustituciones por lote, sin agregar
  busquedas por cada fila ni guardar decisiones en caches globales/contexto de
  cobro. No hay escrituras desde esta politica de lectura.
- La activacion de un cambio **ya pagado** es distinta de una nueva compra:
  conserva firma, hash, revision, participantes y periodo original. Un retraso
  mas alla de la gracia no la rechaza por la elegibilidad de una nueva venta.
  Cierres manuales siguen sin reabrirse automaticamente.
- `_wgs_close_subscription_commercially` usa `set_close`, la API mutante nativa,
  y verifica el estado terminal. No ejecuta un wizard ni silencia errores para
  escribir directamente un estado. Conserva el fin del periodo historico del
  origen; no lo mueve a un dia anterior al inicio. El upsale exige tambien
  como postcondicion que el origen distinto del destino haya quedado cerrado.
- En las postcondiciones, ambas fechas se convierten con la misma API Date.
  Ausencias `False`/`None` no producen un falso desacuerdo de vigencia; fechas
  realmente distintas siguen rechazandose. La doble de Date usada en tests
  ahora reproduce el `None` real de Odoo al convertir un valor ausente.
- Modal y ticket proyectan el mismo precio unitario fiscal del upsale. Se
  elimina la resta paralela de dos totales con IVA redondeados por separado.
  En el ejemplo QA previo el cargo real de $600 tambien se mostraria como $600,
  no $599.99; no se alteraron precios de catalogo ni descuentos.
- La carga de clientes usa registros nativos `pos.data.read`, no un objeto RPC
  temporal que pierde su relacion al serializar. El preflight puede resolver el
  titular de la cotizacion persistida si la relacion no esta cargada; nunca
  sustituye a otro cliente seleccionado ni infiere al titular de participantes.
  El backend sigue verificando la firma/identidad. Si falla la carga, no se
  inicia el pago nativo; tampoco si el cajero cambia de ticket durante el await.
- Un cierre nativo **explicito** cancela el ciclo domiciliado activo y conserva
  cuotas/pagos para trazabilidad. No ocurre al abrir el wizard ni con los crons
  nativos, cierre automatico WGS o generacion de renovacion nativa. El historial
  no se borra. Los domiciliados antiguos cerrados por contabilidad NO se migran
  ni cancelan en bloque por su estado nativo: no debe bloquearse su cobranza.
- El proporcional inicial tiene su propio `first_period_end_date`. La primera
  cuota y el resumen muestran fin del mes, separado del fin del plazo forzoso.

Referencia del adaptador POS comprobada contra el codigo oficial de
[Odoo 19: carga nativa de res.partner](https://github.com/odoo/odoo/blob/19.0/addons/point_of_sale/static/src/app/services/pos_store.js).
No se consultaron ni cambiaron datos de produccion para implementar el arreglo.

### Pruebas locales de esta entrega

**80 Python y 26 JavaScript aprobadas**. Python incluye el gate de sintaxis y
nombres globales, calendario, aplicacion, activacion y lifecycle, mas 13 casos
nuevos de politica/fronteras. JavaScript ejecuta carga/restauracion del titular,
rechazo de otro cliente, fallo de carga/propietarios mezclados y separacion del
fin proporcional. Se mantienen las regresiones previas de descuentos, firma,
UUID, reembolso total, cuotas, cola y tres crons nativos.

**45 tests ORM de operaciones preparados, NO ejecutados**: se agregan al gate
anterior diario sin siguiente factura, reinscripcion antes del cron, upsale el
mismo dia, cierre comercial domiciliado y activacion mas alla de la gracia.
El usuario no dispone de runner/SSH/base desechable; esto sigue siendo una
limitacion de integracion, no una aprobacion implicita de PostgreSQL/Enterprise.

### Repeticion por navegador tras el build

1. Verificar versiones instaladas y recargar POS sin borrar almacenamiento.
   Conservar el ticket fallido 000065 y no intervenir la orden ajena 000058.
2. DAY PASS hoy y retroactivo, renovacion diaria, gratis/WellHub/TotalPass segun
   catalogo, y diario -> mensual: mismo periodo modal/ticket/contrato, sin
   siguiente factura diaria y sin volver a traer el plan DIA.
3. S03615: cotizar y reinscribir sin fabricar factura/cierre nativo para
   desbloquearlo. Comparar tambien una reinscripcion realmente cerrada.
4. Upsale nuevo el mismo dia y otro posterior: IVA y precio modal/ticket iguales;
   origen cerrado con periodo historico intacto; destino/participantes/acceso
   correctos. Refund total no debe resucitar el origen ni futuros cambios.
5. Cliente QA recien creado: alta/renovacion/reinscripcion con borrador, recargar
   y pagar sin buscar otra vez al cliente. Repetir con otro cliente seleccionado:
   rechazo antes de pago, sin reemplazo silencioso ni segundo cobro.
6. Domiciliado nuevo/retroactivo: primer periodo mostrado correctamente, cuotas
   1, 1+12, consecutivos, abonos, liquidacion y anticipos. Cierre comercial
   explicito: sin acceso y reinscribible, cuotas anteriores conservadas; nuevo
   ciclo independiente. No usar cierre contable viejo como migracion masiva.
7. Repetir mensual/cortes 29-31, semestral -> mensual, cambios futuros, pareja/
   trio/individual, descuentos, restricciones POS y devolucion ordinaria.
8. Separar resultados observados por navegador de concurrencia, cambio de dia,
   reintentos tecnicos y entrega fisica al SpeedFace, que no quedan demostrados
   por los tests aislados. No promover a main sin autorizacion posterior.

## Cierre de la continuacion de QA: 2026-10-19

**NO APROBADO para main.** Se continuaron los escenarios independientes a pesar
del fallo diario, exclusivamente en staging, commit `e6087fa`, base
`19.0.1.1.58` y POS `19.0.1.6.4`. No se corrigio codigo funcional durante QA.
La seccion siguiente conserva el primer corte de resultados como historico;
esta seccion lo complementa y sustituye su listado de pendientes.

### Balance acumulado

- 25 ventas simuladas confirmadas, incluidas una venta ordinaria y una
  renovacion con descuento autorizado del 100%.
- Tres devoluciones confirmadas: dos totales de membresia y una ordinaria.
- Un checkout diario fallido, un parcial rechazado, un segundo intento de
  reembolso bloqueado en la interfaz y un preflight rechazado tras recarga.
- Doce contactos QA sinteticos; contratos S03607, S03609-S03618. No se
  intervinieron clientes reales, produccion ni importador bancario.
- 66 tests Python WGS y 22 JavaScript repetidos en esta continuacion: todos
  aprobados. No se repitio el gate sintactico global de otros addons; los 67
  Python del corte anterior incluyen ese gate adicional.
- **40 tests ORM NO ejecutados.** El usuario confirmo que no dispone de
  SSH/runner y base desechable. No se ejecutaron sobre la base operativa.

### Ventas adicionales y resultado

Recibos con prefijo `263-3-`, todos del 19/octubre/2026, caja El Dorado.
En la copia hay referencias de recibo repetidas con ventas historicas: para
identificar QA se deben usar tambien fecha, cliente y monto, no solo el texto
del recibo. No se tocaron las ventas historicas coincidentes.

| Recibo | Contrato | Operacion | Resultado |
| --- | --- | --- | --- |
| 000074 | Sin suscripcion | Agua, $17 | Venta ordinaria confirmada sin flujo de membresia |
| 000075 | S03612 | Mensual, $799 | 19/oct-19/nov, titular con acceso |
| 000076 | S03613 | Upsale inmediato a pareja, $600 | Destino correcto, dos participantes con acceso; origen y centavo de cotizacion fallan, ver hallazgos |
| 000077 | S03613 | Renovacion pareja -> individual, $799 | 20/nov-19/dic programado; pareja y dos accesos actuales conservados; persiste al recargar |
| 000078 | S03613 | Devolver totalmente 000076, -$600 | Destino cancelado, sin acceso; origen S03612 reaparece inconsistente |
| 000079 | S03611 | Reinscribir cerrado -> trio, $1,899 | Selector disponible, tres participantes QA y tres accesos, MENSUALIDAD ED, fin 19/nov |
| 000080 | S03611 | Reinscribir trio cerrado -> individual, $799 | Solo titular, sin participantes anteriores, un acceso, fin 19/nov |
| 000081 | S03611 | Reinscribir mensual cerrado -> domiciliado, $259.58 | Solo proporcional 19-31/oct; contrato hasta 30/sep/2027, acceso activo |
| 000082 | S03614 | Mensual futuro, $799 | 31/ene/2027-28/feb/2027, sin acceso antes del inicio |
| 000083 | S03615 | Mensual historico, $799 | 31/ago-30/sep; sin acceso, mostrado Cerrada. Reinscripcion posterior no cotiza |
| 000084 | S03616 | Semestre vigente, $4,099 | 19/oct/2026-18/abr/2027, un titular con acceso |
| 000085 | S03616 | Semestre -> mensual, $799 | Programa 19/abr-19/may/2027; conserva semestre actual, no cobra ni asigna seis meses al destino |
| 000086 | S03616 | Renovar individual -> pareja futura, $1,398.99 | Programa 20/may-19/jun/2027; titular actual intacto, nuevo participante sin acceso anticipado. Borrador necesitaba recuperar cliente tras recarga |
| 000087 | Sin suscripcion | Devolver agua de 000074, -$17 | Devolucion ordinaria confirmada, sin bloqueo de membresia |
| 000088 | S03617 | Nueva quincena, $450 | QUINCENA ED de dos semanas, 19/oct-1/nov; titular y acceso correctos |
| 000089 | S03618 | Nueva anualidad, $7,200 | ANUALIDAD ED de un anio, 19/oct/2026-18/oct/2027; acceso activo en ambas sedes |

Para S03611 el usuario autorizo especificamente una factura QA **solo borrador**.
Se creo un unico anticipo fijo de $1 para permitir el cierre nativo y preparar
reinscripciones reales, con motivo Fin del contrato. No se publico, timbro,
envio ni pago. Ese documento y los cierres QA permanecen como evidencia; no se
crearon otras facturas ni se cambiaron fechas de contratos pagados para forzar
activaciones futuras. La captura 33 documenta el borrador.

### Hallazgos pendientes

1. **Alta: checkout DAY PASS rechazado.** Sigue abierto el defecto documentado
   abajo: misma vigencia diaria pero fecha opcional esperada `None` frente a
   `False` ORM. Recibo 000065 permanece en Pago, sin membresia aplicada. Impide
   aprobar diarios y la transicion diario -> mensual de extremo a extremo.
   Referencias: `pos_order.py:3239`, `subscription_application.py:66`.

2. **Alta: upsale no deja cerrado coherentemente el origen.** S03612 inicia el
   19/oct; al hacer upsale el mismo dia termina el 18/oct, pero sigue En progreso.
   El destino S03613 si tiene pareja y vigencia correctas. El directorio muestra
   el vencimiento del origen; tras devolver el destino queda el origen visible,
   sin acceso y sin Renovar/Cambiar Plan disponibles. No desaparece recargando.
   `_wgs_close_source_subscription_after_upgrade`, `pos_order.py:4071`, escribe
   inicio del destino menos un dia y da por bueno cualquier retorno del primer
   metodo de cierre. No comprueba estado final ni procesa un posible wizard.
   La implementacion Enterprise de ese retorno no se inspecciono con ORM:
   retorno de wizard es hipotesis, estado inconsistente es evidencia observada.
   Capturas 29-31 y estado despues de 000078.

3. **Alta: una fuente vencida aparece reinscribible pero no logra cotizar.**
   S03615 se creo con 31/ago-30/sep; hoy aparece Cerrada y ofrece Reinscribir.
   Al abrir, muestra "No se pudo consultar el cobro de reinscripcion"; tampoco
   cotiza al elegir PREMIUM 619. Consola muestra RPC_ERROR, sin traceback Python.
   La UI clasifica como cerrado al superar su limite, mientras el guard de
   `pos_order.py:3893` exige tokens terminales del estado nativo; el builder de
   cotizacion aplica ese guard en `pos_order.py:1345`. Esta diferencia es una
   causa probable, no una causa runtime confirmada sin traceback/ORM. Captura 45.
   Contrasta con S03611 realmente cerrado por el wizard: sus reinscripciones
   trio, individual y domiciliado si se pagaron y aplicaron.

4. **Alta: recargar borrador pierde la resolucion del cliente.** Borrador 000086
   conserva producto PAREJA y $1,398.99, pero muestra Cliente en lugar del titular.
   Validar rechaza "La cotizacion no corresponde al cliente, empresa, paquete u
   operacion del ticket". La guarda impidio aplicar una identidad incorrecta.
   Buscando al titular original en el selector nativo y pulsando Enter se cargo
   desde servidor; seleccionandolo de nuevo se pudo pagar la misma venta una
   sola vez y se conservaron sus dos periodos futuros. No es evidencia de que
   el ID se borre de la base: indica al menos una relacion no resuelta al
   recargar. Revisar carga de partners y `subscription_payment_guard.js:43`
   junto con `subscription_ticket.js:101`. Capturas 48-51. **Recarga automatica
   no aprobada**, aunque la recuperacion manual funciono.

5. **Media, operacion por definir: cerrar nativo no termina domiciliado.**
   Tras cerrar S03611 con motivo Fin del contrato, backend permanece Cancelado,
   ofrece Volver a abrir y fin 19/oct; POS sigue En progreso, fin 30/sep/2027 y
   acceso activo. No es cache ni reapertura de la fila nativa. El codigo lo
   hace deliberadamente: `sale_order.py:2582` del POS y `sale_order.py:710` base
   toman el contrato domiciliado como autoridad, ignorando cierre nativo para
   no bloquear adeudos por cierres contables. Falta aclarar/proveer un cierre
   comercial explicito que no se confunda con el cierre contable; no debe
   arreglarse reactivando el problema de adeudos. Capturas 39 y 41. Este escenario
   no demuestra por si solo una regresion del refactor y no se declara pasada
   la reinscripcion al mismo domiciliado usando el cierre nativo.

6. **Baja: modal de upsale difiere un centavo del ticket.** Credito $799 sobre
   pareja $1,398.99 cotiza $599.99; ticket, pago y recibo 000076 cobran $600.
   Validar calculo central antes/despues de IVA y redondeo; no ocultar cambiando
   solo el texto. Captura 29 y recibo 000076.

7. **Baja: texto domiciliado llama proporcional al plazo completo.** La primera
   tarjeta dice correctamente 19-31/oct y $259.58, pero el resumen dice
   "Primer periodo proporcional: 19 oct 2026 - 30 sep 2027". Capturas 37, 46-47.

### Cobertura aprobada y sus limites

| Grupo | Evidencia aprobada | Limite de lo comprobado |
| --- | --- | --- |
| Mensual | Alta hoy, pasada y futura; renovar mismo paquete; corte conservado | Recuperar corte 31 despues de febrero requiere periodo posterior |
| Fechas 29/30/31 | Cotizaciones enero -> 28/feb; alta 31/ene pagada; 31/ago -> 30/sep pagado | No se cambio reloj ni se forzo renovar un inicio futuro |
| Semestre/mensual | Mensual -> semestre -> mensual y semestre vigente -> mensual, todos pagados | Programacion observada; activacion futura no ejecutada |
| Otros plazos | Altas quincenal y anual pagadas; planes y fechas exactos del catalogo, sin heredar mensual | No prueba todas las combinaciones de cambio entre esos plazos |
| Participantes | Alta pareja; reinscribir trio; trio -> individual; pareja -> individual futura; individual -> pareja futura | No prueba participante historico que pasa a titular ni entrega fisica |
| Domiciliados | Alta retroactiva febrero, cuotas 1+12, abono, liquidacion, sin acceso con adeudos y reactivacion al quedar al corriente; anticipos | Cuotas/pagos del nuevo ciclo legacy no ejercitados |
| Seleccion domiciliada | Solo 1; 1+12; marcar 3 incluye 2; desmarcar 2 retira 3; IVA y fecha inicial correctos | Consecutivos iniciales 1-3 comprobados en cotizacion, sin un nuevo pago para esa combinacion |
| Prorrateo | Reinscribir mensual -> domiciliado el 19/oct cobra $259.58, sin ultimo mes obligatorio | Mismo domiciliado y alineado no domiciliado no aprobados |
| Descuentos | Autorizacion 50% y 100%; siguiente renovacion cotiza normal, sin heredar descuento | No se cambiaron listas fiscales ni otras posiciones fiscales |
| Devoluciones | Parcial de membresia rechazado; total confirmado; repetido no seleccionable; venta/devolucion ordinaria confirmadas | Cancelacion durable de toda la cola tras refund pendiente ORM |
| Acceso | Activo/no activo congruente en casos aprobados; multisede domiciliado; resincronizacion sin duplicar persona visible | No pruebas de hardware, zona horaria del equipo ni entrega al gateway |
| Restricciones POS | Facturar deshabilitado Pago/Ordenes; Informacion ausente; teclado precio/descuento bloqueado para membresias | No auditoria de permisos de backend fuera del POS |
| Recarga | Cambios ya pagados persisten; borrador recuperable manualmente | Resolucion automatica del cliente fallo; replay/red perdida no ejercitados |

### Pendientes sin simular como aprobados

- Resolver y repetir los hallazgos altos; conservar el rechazo de incoherencias,
  la atomicidad y la firma, no quitar guardas para hacer verde la prueba.
- Suite ORM Enterprise/PostgreSQL de 40 tests, locks y dos workers. Sin acceso
  a runner/base desechable, queda bloqueada por infraestructura, confirmado por
  el usuario. No convertir esta carencia en permiso para usar produccion.
- Activacion futura real, recuperacion heredada de review, fallo transitorio y
  reintento, tres crons nativos, ultimo dia 23:59:59/inicio 00:00 y medianoche
  local. Ventas hechas despues de las 18:00 conservaron fechas, pero no prueban
  por si mismas esos bordes temporales.
- Doble click/respuesta perdida/reenvio concurrente, dos altas simultaneas y
  dos renovaciones sobre la misma revision. Una recarga no sustituye estos tests.
- Cadena de cambios futuros cancelada por refund: cancelar sin activar es solo
  comprobacion visual; falta verificar recibos/cola a nivel ORM y su no activacion.
- Reinscripcion diaria, mismo domiciliado tras terminar plazo y nuevo ciclo
  legacy; participante anterior como nuevo titular; alineado no domiciliado;
  cambios entre todos los plazos, IVA excluido/otra posicion fiscal.
  No se reutilizaron clientes reales ni se alteraron catalogos para fabricar casos.
- Repetir matriz de caja en Santa Monica: esta evidencia operativa se obtuvo
  en El Dorado, no se presenta como prueba de ambas cajas.

### Residuos QA y evidencias

Se conservaron las ventas y devoluciones sinteticas para trazabilidad. El ticket
000065 sigue en Pago; la orden ajena 000058 no se modifico. No limpiar cache,
almacenamiento ni borrar pedidos para dar por resuelto un checkout fallido.
El unico borrador contable autorizado de S03611 sigue sin publicar. S03611
queda cerrado nativamente pero su contrato domiciliado sigue activo, conforme
al hallazgo 5; S03612 queda como evidencia del upsale inconsistente.

Capturas 01-54 y `estado-pruebas.json` en
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-staging-qa-20261019/`.
No contienen claves de acceso ni PIN guardados intencionalmente. Las capturas
son evidencia de interfaz, no sustituyen una lectura ORM transaccional.
Solo este documento cambia en el repo; sin commit, push ni merge en esta QA.

## Primer corte de pruebas por navegador: 2026-10-19

Resultado parcial: **NO APROBADO para promover a main**. Build probado en
`staging-portal.spinbike.mx`, commit `e6087fa`; versiones instaladas verificadas
en Aplicaciones: base `19.0.1.1.58`, POS `19.0.1.6.4`. El usuario confirmo el
aislamiento del gateway SpeedFace de produccion antes de las ventas simuladas.
Solo se operaron clientes sinteticos `QA WGS 20261019`; no se intervino
produccion, importador bancario ni clientes reales de la copia.

### Evidencia operativa

11 ventas simuladas confirmadas, un reembolso total confirmado y un intento de
venta diaria rechazado. Tambien se comprobo el rechazo de reembolso parcial.
Caja El Dorado, recibos con prefijo `263-3-`; importes incluyen IVA.

| Recibo | Contrato | Operacion | Resultado observado |
| --- | --- | --- | --- |
| 000061 | S03607 | Nueva TODO INCLUIDO, $799 | MENSUALIDAD ED, 19/oct-19/nov; una persona activa en El Dorado |
| 000062 | S03607 | Renovacion igual paquete, $799 | Fin 19/dic, siguiente periodo 20/nov-19/dic; acceso conservado |
| 000063 | S03607 | Renovar a SEMESTRE, $4,099 | Cambio pagado 20/dic/2026-19/jun/2027; mensual vigente intacto |
| 000064 | S03607 | Volver a mensual tras semestre futuro, $799 | Segundo cambio 20/jun-20/jul/2027, no seis meses; ambos cambios visibles |
| 000065 | Sin contrato aplicado | DAY PASS de ayer, $99.99 | Rechazo de vigencia al validar; permanece en Pago en el POS |
| 000066 | S03609 | Domiciliado desde 15/feb, meses 1 y 12, $928.51 | Proporcional $309.50 mas ultimo mes $619.01; sin acceso con adeudos |
| 000067 | S03609 | Abono de marzo y abril, $1,238.02 | Cuotas pagadas bloqueadas; conserva adeudos y no activa acceso |
| 000068 | S03609 | Liquidar mayo-octubre, $3,714.06 | Acceso activo; una persona, sitios El Dorado y Santa Monica |
| 000069 | S03609 | Adelantar noviembre-diciembre, $1,238.02 | Se permite estando al corriente; al pagar todo el plazo ya no permite otro cobro |
| 000070 | S03610 | Pareja historica, $1,398.99 | Dos participantes QA persistidos; MENSUALIDAD ED, 18/sep-18/oct |
| 000071 | S03607 | Reembolso total de 000064, -$799 | Confirmado; ficha deja de mostrar membresia activa y acceso |
| 000072 | S03611 | Mensual con autorizacion de 50%, $399.50 | Acceso activo; siguiente renovacion cotiza $799 sin descuento heredado |
| 000073 | S03611 | Renovacion con autorizacion de 100%, $0 | Fin 19/dic; siguiente renovacion vuelve a $799 y conserva corte 19 |

El intento parcial de 0.5 unidades de 000064 se rechazo antes de sincronizar:
"Las membresias solo permiten reembolso total, sin cambiar cantidad, precio ni
descuento." Se descarto solo ese borrador QA y se repitio con una unidad completa.
No hubo devolucion parcial confirmada. La cancelacion de otras compras futuras
del mismo contrato tras el reembolso no se inspecciono a nivel ORM.

En S03610 se intento preparar un cierre por backend para probar reinscripcion.
El cierre nativo fue rechazado porque no tenia facturas; posteriormente se
cancelo solo ese contrato QA. Esa cancelacion elimina su estado de suscripcion
y el directorio lo muestra sin historial visible, por lo que **no constituye
una prueba de reinscripcion de una suscripcion cerrada**. No se alteraron fechas
despues de cotizar ni se crearon facturas para forzar el escenario.

Otras comprobaciones aprobadas: Factura deshabilitada en Pago y Ordenes; menu
Acciones sin Informacion; precio/descuento del teclado bloqueados en membresias;
no ofrece Nueva suscripcion en contratos activos; selector de pareja permite
buscar y seleccionar otro QA; resincronizar S03611 conserva una persona activa,
fechas y paquete, con enfriamiento visible. Las cuotas iniciales y de renovacion
domiciliadas muestran IVA y fecha real de arranque del proporcional. El primer
mes futuro seleccionado tiene tarjeta blanca, distinta de las cuotas pagadas.

### Hallazgo bloqueante: fechas vacias en pases diarios

Se reprodujo en caja el error "La vigencia aplicada no coincide con la vigencia
contratada" al validar DAY PASS del 18/oct. No quedo contrato aplicado ni persona
para el cliente QA Diario; el ticket 000065 sigue pendiente localmente. **No
borrar almacenamiento ni reintentar cobros en bloque para ocultar este error.**

La inspeccion acota una causa probable a la representacion de fecha vacia:
`pos_order.py:3239` convierte `next_billing_date=False` con `fields.Date.to_date`,
mientras `subscription_application.py:66` compara directamente con la fecha
ORM. El sellado ya elimina correctamente la siguiente factura para un dia
(`subscription_operation.py:135`); no debe reintroducirse una factura recurrente
para eludir el rechazo.

Se ejecuto el metodo real de postcondiciones con la fixture aislada existente,
sin editar fuentes: fechas de inicio/fin iguales y correctas, corte 0, siguiente
factura ORM `False` y esperada `None` producen exactamente el rechazo. Cambiar
solo la representacion esperada a `False` lo acepta. Esto demuestra el defecto
de comparacion, pero no sustituye la inspeccion ORM de los valores reales ni la
prueba de checkout diario sobre el build corregido. Severidad **alta**: impide
ventas validas de un dia y bloquea probar diario -> mensual de extremo a extremo.

Correccion requerida: una convencion consistente para fechas opcionales en la
frontera cotizacion/adaptador/postcondiciones, conservando el rechazo de fechas
realmente distintas. Agregar regresion de `None`/`False`, diario hoy/retroactivo,
renovacion diaria, reinscripcion diario -> mensual y cambio mensual -> diario.
No quitar postcondiciones, firmas ni atomicidad. No se aplico codigo durante
esta sesion de pruebas, ni se hizo commit/push/merge.

### Observaciones no bloqueantes

- En alta domiciliada, el texto "Primer periodo proporcional" usa el fin del
  contrato completo, aunque la tarjeta del primer mes y el importe son correctos.
  Severidad baja; debe mostrar el fin de esa cuota, no el del plazo forzoso.
- No hay impresora fisica disponible en staging: aparece un aviso despues de
  ventas y puede interceptar la siguiente accion. Se continuo sin imprimir; no
  se reintento el cobro ni se cambiaron ajustes globales de impresion.
- El selector de participantes llega a renderizar unos 3,002 elementos antes
  del filtro. Observacion de rendimiento, no fallo comercial demostrado.

### Cobertura pendiente y condicion de salida

No se declara completada toda la matriz. Faltan reinscripcion real desde estado
cerrado, diario -> mensual, participantes en reinscripcion y retiro de antiguos
participantes al pasar a individual, prorrateo de reinscripcion alineada,
upsale inmediato, venta ordinaria no recurrente, devolucion repetida,
reconexion/reenvio del mismo ticket y bordes de corte 29/30/31 en el despliegue.
La cadena mensual -> semestre -> mensual fue pagada y programada, pero **no se
adelanto el reloj ni se verifico su activacion futura**.

Siguen pendientes los 40 tests ORM sobre Odoo 19 Enterprise/PostgreSQL con dos
workers, incluido ultimo dia inclusivo, conflicto de crons, recuperacion de
`review`, fallos tecnicos y concurrencia. No se ejecutan desde esta validacion
de navegador; requieren una copia desechable con acceso al runner Odoo. Las
67 pruebas Python y 22 JS historicas no equivalen a este gate de integracion.
Acceso activo en Odoo no demuestra entrega fisica a SpeedFace.

Capturas 01-24 y estado estructurado guardados fuera del repo en
`/Users/apreza/.codex/visualizations/2026/02/18/019c72fb-fa85-7b22-a4fa-20aa1262c18f/wgs-staging-qa-20261019/`.

## Preparacion de entrega y build: 2026-10-19

Solicitados commit y push de la recuperacion automatica a `staging`. Se
repitieron 67 tests Python y 22 JavaScript, todos aprobados. El usuario aplicara
el build y los upgrades y confirmara antes de iniciar pruebas por navegador.
Versiones objetivo: base `19.0.1.1.58` y POS `19.0.1.6.4`. No se ha ejecutado la
suite ORM ni validacion de caja sobre este despliegue. Las menciones de codigo
local mas abajo describen el estado previo a esta entrega.

## Recuperacion automatica de activaciones: 2026-10-19

Implementado localmente en `staging`, POS `19.0.1.6.4`; mantiene la dependencia
base `19.0.1.1.58`. Sin commit/push ni despliegue desde esta iteracion. Las
secciones siguientes son historicas: esta seccion sustituye su cuarentena de
operaciones en `review`. No se modifica el importador bancario.

### Comportamiento

- Se elimina la escritura de nuevas operaciones en `review`. El valor se
  conserva solo por compatibilidad con registros anteriores, que vuelven a
  entrar automaticamente en la cola de activacion. No hay paso de aprobacion
  manual para una compra comercialmente valida.
- Si la huella coincide, se aplica directamente. Si solo difiere el estado por
  un cierre en el ultimo dia inclusivo, se exige que coincida exactamente la
  huella normalizada y evidencia de OdooBot, motivo de cierre nativo, fechas de
  cierre/cobro y seguimiento del estado. Solo entonces se restaura el estado
  anterior y se aplica el paquete firmado dentro del mismo savepoint.
- No se ignoran diferencias de titular, empresa, paquete, plan, precio,
  participantes o fechas. Una cancelacion manual no se reabre. Una operacion
  cancelada/reembolsada o un ticket sin pagar no se activan.
- Los fallos tecnicos revierten la aplicacion parcial y conservan la compra en
  `scheduled`, con diagnostico, contador y proximo intento (15 minutos minimo,
  ejecutado por los crons existentes). No se repite un intento dentro del mismo
  lote; los contratos sin fallos tienen prioridad sobre reintentos. Una cola
  ajena no queda bloqueada por otro cliente. Se mantienen lotes de 100.
- La lectura explicita de la ficha POS intenta recuperar solo las compras
  pagadas ya exigibles de ese cliente/empresa antes de elegir Renovar/Reinscribir.
  No ejecuta una activacion global ni adelanta beneficios futuros. La cotizacion
  tambien termina periodos exigibles antes de calcular la proxima compra.
- Antes de cobrar se comprueba que siga existiendo el plan firmado. Si un pago
  exigible no puede aplicarse, se impide cobrar otra vez sobre la misma fuente;
  no se considera resuelto ignorando el error o concediendo un periodo inventado.
- La tarjeta ya no solicita una revision inexistente. Un error tecnico muestra
  activacion automatica pendiente, no una tarea para el cajero. Los errores de
  concurrencia SQL siguen el reintento transaccional nativo de Odoo.
- Se conservan hashes, comprobantes, importes y fechas originales. La proteccion
  de los tres crons nativos sigue siendo la prevencion principal del cierre
  anticipado; la recuperacion cubre compras heredadas del defecto anterior.

### Validacion

67 tests aislados Python y 22 JavaScript aprobados. Incluyen recuperacion por
estado, rechazo de cambios comerciales reales/cancelacion manual, recuperacion
de compras heredadas, reintento tras fallo tecnico, no duplicacion, equidad de
colas y rechazo de plan inexistente antes del pago. SQL ejercitado en SQLite con
traduccion explicita de exclusion de arrays; NO prueba PostgreSQL.

40 tests ORM de operaciones preparados, NO ejecutados localmente. Sigue siendo
obligatorio correr la suite en la copia desechable con el build exacto de Odoo
19 Enterprise, incluyendo locks/savepoints y dos workers.

Pruebas nuevas prioritarias en esa copia:

1. Reproducir un cierre nativo por OdooBot en el ultimo dia, con cambio pagado
   para el siguiente: primera activacion recupera y aplica exactamente la compra.
2. Una compra heredada en `review` se aplica sin nuevo pago ni accion manual.
3. Omitir el plan en el handler de prueba: rollback sin cambio comercial ni
   cuarentena; retirar el fallo y comprobar la aplicacion al reintentar.
4. Abrir la ficha antes del cron: aplica solo pagos exigibles de ese cliente,
   refresca el paquete/boton, no activa otros socios ni periodos futuros.
5. Cierre manual, reembolso, cambio real de precio/participantes y dos compras
   futuras: no reapertura indebida, no recobro y orden de aplicacion conservado.
6. Muchas colas fallidas junto a clientes nuevos: los nuevos progresan y cada
   intento queda acotado. Ejecutar de nuevo los tres crons nativos: no cierran WGS.

No se garantiza exito frente a datos corruptos, cancelaciones expresas o caidas
de infraestructura: esas condiciones no justifican omitir controles. El criterio
de salida es que las ventas validas se apliquen sin cuarentenas ni recobros, y
los fallos transitorios se recuperen automaticamente. No promover sin la prueba
ORM y operativa.

### Reparacion puntual de produccion autorizada

Solo `S01905`, compra POS `14488` / linea `25882`, ticket `2648-8-000088`.
Cobro de $250 del 15/octubre conservado. Aplicada SEMANA SM del 16 al 22/octubre,
siguiente cobro 23/octubre; sin extender desde la fecha de reparacion. Restaurado
acceso en Santa Monica con el horario general correspondiente al paquete.
Dry-run, reparacion atomica y verificacion independiente correctos; se retiro la
accion temporal. Personas existentes conservadas, sin crear/eliminar/consolidar.
Upsert `34882` encolado; entrega fisica a SpeedFace no verificada. No se cambiaron
configuraciones globales de crons ni otros contratos en produccion.

## Entrega para pruebas: 2026-10-15

Commit y push a `staging` solicitados. Se repitieron satisfactoriamente 53 tests
Python y 20 JavaScript; sigue pendiente la suite ORM sobre el build exacto.
Actualizar ambos addons: base `19.0.1.1.58`, POS `19.0.1.6.3`. Sin merge a main
ni nuevos cambios de datos en produccion. Los estados locales mencionados mas
abajo describen la preparacion del 14/octubre, anterior a esta entrega.

Para las pruebas manuales usar clientes de prueba y comprobar siempre modal,
ticket, ficha de suscripcion y control de acceso. No basta con el estado visual
del directorio. Crear cotizaciones nuevas tras upgrade/recarga; las ya firmadas
conservan sus condiciones. No borrar almacenamiento si quedan tickets pendientes.
No conectar la copia de pruebas a dispositivos o gateways de produccion.

El conflicto de crons requiere dos momentos: ultimo dia pagado y dia siguiente.
No basta ejecutar el cron hoy sobre un contrato que vence dentro de un mes. En
la suite ORM se congelan fechas sin cambiar el reloj del servidor. En pruebas
operativas puede usarse un contrato corto de prueba que venza hoy y un cambio
pagado para manana. Verificar hoy que los jobs nativos no lo cierren ni cambien
su paquete; manana activar WGS y verificar el destino comprado. No modificar
las fechas de una fuente despues de cotizar/pagar: eso invalida su revision.

## Frontera de aplicacion WGS POS: 2026-10-14

Version base `19.0.1.1.58`, POS `19.0.1.6.3`. Implementacion local en `staging`,
sin commit/push ni despliegue de codigo en produccion. Alcance WGS/POS; no
incluye importador bancario, loyalty ni cambios al protocolo/identidades SpeedFace.
Los estados y resultados anteriores de este documento son registros historicos.
Separadamente se repararon, con autorizacion puntual, los dos contratos del
incidente del 12/octubre; ver el registro al final de esta seccion.

### Cambios e invariantes

- Cotizacion firmada como autoridad del plan/precio/periodo comprado. La lectura
  de una operacion firmada no sustituye el plan por metadata duplicada ni por
  el catalogo actual. Sin plan existente no se admite una nueva cotizacion.
- Una frontera de aplicacion para cobro inmediato y activacion futura. Antes de
  registrar la aplicacion se verifican titular/empresa, paquete/plan, cantidad,
  precio recurrente sin descuento heredado, participantes y periodo persistido.
- Un cambio programado no altera el periodo ni beneficios actuales. Cambiar
  solo el plan del mismo producto tambien espera al siguiente periodo.
- Domiciliacion valida contrato y cuotas seleccionadas contra el pago, sin
  confundir su cartera con la vigencia ordinaria. El reembolso total valida
  cancelacion de la membresia, contrato domiciliado y cambios futuros.
- Adaptador nativo Odoo 19 separado: plan exclusivamente en `sale.order.plan_id`;
  nunca se escribe su campo relacionado de la linea. Alta, upsale, renovacion y
  reinscripcion construyen sus lineas con el mismo adaptador.
- Eliminada la cadena privada sin llamadas de creacion alternativa de upsell.
  El flujo vigente de Cambiar paquete y su credito se conservan.
- Activacion verifica la huella original del pago, conserva locks/savepoints y
  pasa por las mismas comprobaciones que checkout. Si falla, revierte solo la
  activacion y deja la operacion en revision; no marca un resultado incorrecto
  como aplicado ni vuelve a cobrar.
- Cola seleccionada por cabecera de suscripcion antes de limitar el lote. Una
  revision bloquea su cola, no otras. Se procesan cambios consecutivos ya
  exigibles dentro del mismo presupuesto, nunca mas de 100 por ejecucion.
- Cierre excluye cambios pagados exigibles pendientes de activacion y contratos
  domiciliados dentro del plazo, evitando ocupar repetidamente el lote con
  contratos que todavia no deben cerrarse. Sin cambios de frecuencia ni commits
  manuales; se usa exclusivamente el cursor/transaccion de Odoo.
- Una sola regla de propiedad del ciclo de vida: sitios de acceso persistidos,
  contrato domiciliado o evidencia de una operacion comercial POS pagada y
  positiva (incluye ventas autorizadas al 100%). Cobrar una factura nativa
  mediante `pending_charge` no transfiere por si solo esa responsabilidad a WGS.
- Los tres crons nativos (facturacion, expiracion y recordatorios) excluyen esos
  contratos de sus selecciones ORM y de los resultados SQL de expiracion. Se
  filtra antes del limite ORM y tambien antes de cerrar lotes explicitos. Un
  lote explicito totalmente WGS termina vacio, sin convertirse en busqueda global.
- El cron WGS solo cierra contratos de su responsabilidad. El cierre manual
  nativo se conserva. No se cambian flags/frecuencias de crons en la base ni se
  agregan cursores, transacciones, threads o conexiones externas. Se retira del
  XML la desactivacion global del cron nativo; esto NO reactiva crons ya apagados.
- Una sola extension PaymentScreen para preflight y politica de solo tickets.
  Se conservan bloqueo de Facturar/Informacion, reembolsos, apertura de puerta,
  bloqueo/desbloqueo, manuales, WellHub, TotalPass, multisede y bitacoras.
- El upgrade no recalcula ventas aplicadas ni migra fechas, pagos o personas. Los
  snapshots previos conservan sus reglas y fechas contratadas.

### Puerta de validacion

Las pruebas comerciales ahora usan `product.pricelist.item` con `plan_id`, el
esquema nativo de esta instalacion Odoo 19. El helper de compra pasa por
`pos.order._process_order` con payload de linea y pago nativo; ya no simula un
cobro escribiendo solamente `state=paid`.

Se inspecciono un checkout local de Odoo 19 Enterprise, pero no hay un runtime
Odoo ejecutable con sus dependencias y base PostgreSQL. La suite ORM y sus locks/savepoints,
restricciones y hooks no se han ejecutado aqui. No promover a main hasta pasar
esa suite y las pruebas operativas. Los tests aislados no sustituyen este paso.
El checkout Enterprise inspeccionado no coincide con la revision reportada por
produccion: el gate debe utilizar el build exacto de staging.

Resultado local de esta iteracion: 53 pruebas Python y 20 JavaScript aprobadas,
mas sintaxis de todos los modulos JS del addon, referencias de assets y
`git diff --check`. La seleccion SQL se ejecuta localmente sobre SQLite para
comprobar orden/filtros/limites; esto NO valida PostgreSQL ni la concurrencia ORM.

Ejecutar la suite en una copia desechable de staging, desconectada de gateways,
cajeros y dispositivos; nunca sobre la base operativa. Con la configuracion y
addons de staging, indicando el nombre real de esa copia:

```sh
venv/bin/python3 src/odoo-bin -c odoo.conf -d WGS_POS_VALIDATION_DB \
  -u witann_group_subscriptions,witann_group_subscriptions_pos --test-enable \
  --test-tags /witann_group_subscriptions,/witann_group_subscriptions_pos --stop-after-init \
  --max-cron-threads=0 --no-http
```

Los 35 casos ORM de operaciones POS incluyen regresiones del conflicto nativo;
tambien se actualizan los fixtures base a `type`, `product_uom_id` y plan en la
cabecera. Esto no constituye un resultado de ejecucion ORM.

En staging operativo: build, actualizar WGS base a `.1.1.58` y POS a `.1.6.3`; recargar las cajas
cuando sus tickets esten sincronizados. No borrar almacenamiento local.

| Prueba | Resultado esperado |
| --- | --- |
| Nueva mensual y diaria | Plan, precio y fechas de la cotizacion; diario sin siguiente factura |
| Reinscribir diario -> mensual, mensual -> trimestre/semestre/anual y a la inversa | Plan destino y plazo comprado, sin heredar el anterior |
| Reinscribir pareja/trio -> personal y personal -> pareja/trio | Titular/participantes/cupo correctos, sin participantes anteriores colgados |
| Renovar mensual -> anual y semestre -> mensual | Periodo previo intacto; paquete, plan y participantes nuevos al terminarlo |
| Cambiar plan del mismo producto al renovar | Tambien programado; no cambia beneficios de inmediato |
| Dos renovaciones futuras; cron atrasado | Orden de compra conservado, aplicacion una sola vez y sin recobro |
| Cola en revision junto a otro cliente elegible | La segunda suscripcion sigue avanzando |
| Mas cambios exigibles que el limite del cron | Fuentes pendientes pagadas no se cierran por adelantado |
| Facturacion, expiracion y recordatorios nativos activos: ultimo dia inclusivo con cambio pagado | Ninguno cierra, factura ni recuerda deuda de WGS; acceso previo vigente |
| Dia siguiente: crons nativos antes/despues de activacion WGS | Cambio pagado aplicado una vez; paquete/plan/horario destino y fechas firmadas |
| Membresia WGS de backend y contrato domiciliado, sin venta POS | Tampoco son procesados por automatizaciones nativas |
| Suscripcion ajena a WGS y cobro POS de factura nativa | Sigue bajo facturacion/cierre nativos; WGS no la cierra |
| Cierre manual de membresia WGS | Accion explicita conservada; no confundir con cierre automatico |
| Catalogo cambia despues de pagar una renovacion futura | Al activarse conserva precio, plan y fechas comprados |
| Reinscribir trimestral con 100% autorizado y luego renovar | Primer ticket cero; siguiente cobro normal y plan trimestral |
| Domiciliado retroactivo, abono parcial de meses, ponerse al corriente y adelantar | Cartera exacta; acceso solo al corriente; conserva ciclos anteriores |
| Reembolso total con cambios futuros; intento parcial/repetido | Cancela todo lo correspondiente; rechaza parcial y duplicado |
| Respuesta de cobro perdida/reintento/fallo de acceso | Una aplicacion comercial; reintenta solo proyeccion de acceso |
| Inicio/fin inclusivos, corte 29/30/31, alineados y multisede | Calendarios, sitios, horarios y bloqueos conservados |
| Facturar, Recibo/Factura e Informacion en distintas vistas | Restricciones vigentes, con impresion de ticket funcionando |

La concurrencia con dos workers y entrega real de acceso a dispositivo de prueba
siguen siendo validaciones operativas obligatorias. No se cambio la asignacion
de IDs ni el protocolo SpeedFace. La sustitucion del guard DOM restante y de los
setters dinamicos del ticket no se incluye sin una suite de carga/UI contra el
build exacto de Odoo; esos riesgos no se dan por resueltos en esta iteracion.
En la copia desechable, probar expresamente los tres jobs nativos con sus flags
activos; ejecutar sus metodos de forma controlada y con fechas congeladas. No
habilitar automatizaciones ni conexiones a dispositivos de produccion en esa copia.

Estado: implementacion local y pruebas aisladas ejecutadas. NO desplegado desde
esta tarea; NO validado todavia contra Odoo 19 Enterprise. NO autoriza promover a
main ni ejecutar reparaciones historicas. La auditoria original conserva el
diagnostico del checkout previo en `AUDITORIA_FLUJOS_SUSCRIPCIONES_2026-09-28.md`.

### Incidente y reparacion puntual autorizada: 2026-10-14

- Tickets `2648-8-000039` y `2648-8-000040`, fuentes `S02753` y `S01402`.
  Cambio pagado de Estudiante a Horario Especial, con periodo firmado
  14/octubre-13/noviembre y siguiente cobro 14/noviembre.
- OdooBot cerro ambas fuentes durante el ultimo dia inclusivo, 13/octubre. La
  activacion encontro la revision modificada y dejo las compras en revision.
  La huella coincide con la cotizada al restaurar solamente el estado activo.
- En produccion estaban activos los tres jobs nativos. El core inspeccionado
  incluye `end_date <= hoy` en facturacion/cierre automatico. Es una ruta que
  reproduce el defecto; el historial no identifica por si solo cual cron cerro
  cada registro. No se atribuye un job concreto sin esa evidencia.
- Reparacion atomica solo de esas dos compras, con dry_run, locks, comprobacion
  de revision/cotizacion y verificacion posterior por otra conexion. Aplicacion
  mediante el handler existente y resincronizacion normal del acceso. Se
  conservaron fechas firmadas, cobros, hashes y personas existentes; sin fusionar
  personas ni intervenir contratos adicionales. Se retiro la accion temporal.
- Resultado confirmado: ambos en progreso, mensualidad SM, Horario Especial,
  acceso habilitado en Odoo. Upserts `33994`/`33995` encolados; entrega fisica a
  SpeedFace NO verificada. No se modificaron configuraciones globales de crons
  ni se desplego este refactor en produccion.

## Reglas confirmadas

- Nueva: solo sin historial; inicio elegido explicitamente, incluso retroactivo.
- Renovar: conserva el periodo pagado y agrega el plazo del paquete comprado.
  Si cambia el paquete, beneficios y participantes entran al terminar el periodo
  actual. La ficha muestra el paquete actual y el cambio futuro por separado.
- Reinscribir: origen cerrado/cancelado; nuevo paquete, plan, participantes e
  inicio explicitos. En planes alineados se prorratea tanto al repetir paquete
  como al cambiarlo.
- Cambiar paquete inmediato: conserva el flujo de upsale, distinto de renovar
  cambiando paquete al siguiente periodo.
- Domiciliado: conserva seleccion de mensualidades, meses vencidos, anticipos y
  acceso condicionado a estar al corriente. Un nuevo ciclo no borra el anterior.
- Reembolso de membresia: solo total de la linea original (cantidad, precio y
  descuento). Cancela la membresia y sus cambios futuros pendientes; no acepta
  un segundo reembolso del mismo pago. No cambia las reglas de productos normales.
- El descuento autorizado pertenece a un pago, no al precio de futuras compras.
- Las fechas comerciales son locales e inclusivas: inicio a las 00:00 y acceso
  durante todo el ultimo dia. El siguiente cobro es un limite exclusivo. Los
  pases diarios no generan facturas recurrentes nativas.

## Ajuste de corte mensual: 2026-10-14

Implementado localmente en `staging`, version POS `19.0.1.6.1`. Requiere upgrade
del addon antes de abrir POS: agrega `sale.order.wgs_monthly_cutoff_day`.
No modifica main ni las vigencias existentes durante el upgrade.

- Solo planes de exactamente un mes, no alineados ni domiciliados.
- Alta/reinscripcion 20/abril -> 20/mayo inclusive. Corte persistido: dia 20.
- Renovacion continua 21/mayo -> 20/junio, siguiente cobro 21/junio.
- Corte 31: 31/enero -> 28/febrero (29 en bisiesto), luego 1/marzo -> 31/marzo,
  luego 1/abril -> 30/abril. El corte original no se pierde.
- Si se renueva con atraso, el inicio sigue siendo el dia de la operacion;
  el fin usa el corte guardado en el mes siguiente. Reinscribir establece
  un corte nuevo desde la fecha de inicio elegida.
- Las suscripciones sin corte persistido conservan su periodo pagado. Su primera
  nueva compra mensual fija el corte desde el inicio de ese nuevo periodo.
- Los cambios de paquete futuros toman el corte del ultimo periodo pagado en
  cola; no cambian el corte actual hasta aplicarse. Pasar a diario, semestre,
  anual, alineado o domiciliado no propaga un corte mensual residual.
- El corte viaja en el snapshot firmado y se aplica junto con las fechas. Los
  snapshots anteriores conservan sus fechas, con corte cero. Las huellas de
  origen antiguas no cambian por agregar un campo vacio.
- No se modificaron precios, IVA, descuentos, horas de acceso, crons, cuotas
  domiciliadas ni el calendario de reconstruccion de reparaciones historicas.

Pruebas locales: 86 tests Python y 14 tests Node aprobados. Incluyen 1,096 dias
de inicio de 2026-2028 con doce renovaciones por fecha, contratos nuevos,
reinscripciones, adelantos, cola futura, legado y excepciones. Los tests ORM
fueron ampliados/ajustados, pero no ejecutados aqui por falta de Odoo Enterprise.

Pruebas operativas tras upgrade y recarga del POS en staging:

| Caso | Esperado |
| --- | --- |
| Alta mensual con inicio 20/octubre | Fin 20/noviembre, mismo importe |
| Dos renovaciones anticipadas de ese contrato | Fines 20/diciembre y 20/enero, sin desplazamiento |
| Reinscribir diario/semestral en mensual con inicio 20/octubre | Plan mensual y fin 20/noviembre |
| Inicio 31/octubre, renovar anticipadamente | Fin inicial 30/noviembre; siguiente fin 31/diciembre |
| Inicio 31/enero 2027, renovar anticipadamente | Fin inicial 28/febrero; siguiente fin 31/marzo |
| Renovar cambiando paquete mensual | Conserva corte; beneficios/participantes nuevos solo al finalizar periodo previo |
| Semestre -> mensual | Plazo mensual del destino; semestre pagado intacto |
| Mensual -> semestre -> mensual con cambios futuros | Solo la etapa mensual usa corte; no hereda una regla incorrecta de la cola |
| Alineados, domiciliados, diarios, quincenas, semestres y anualidades | Misma regla e importes anteriores |
| Suscripcion y cambio futuro pagados antes del upgrade | Fechas originales intactas, sin recalculo ni doble aplicacion |

No borrar almacenamiento del POS si hay tickets pendientes. Para comprobar la
regla nueva usar una cotizacion nueva: una cotizacion anterior firmada mantiene
su calendario original. No promover a main hasta validar la matriz en staging.

## Responsabilidades

1. `subscription_contract.py`: calendario puro, serializacion canonica y huella.
2. `pos_order_pricing.py`: catalogo y cotizacion con el plan destino explicito.
3. `subscription_operation.py`: firma de cotizacion, validacion, aplicacion
   idempotente, programacion y reintento de la proyeccion de acceso.
4. `pos_order.py`: adaptador nativo Odoo 19 y manejadores comerciales existentes.
   Se retiraron la asociacion por producto aproximado, la inferencia del titular
   por posicion del participante y los helpers de reparacion comercial obsoletos.
5. `sale_order.py` del modulo base: lectura unica del periodo persistido y
   proyeccion central de acceso. No reconstruye vigencias desde el plan actual.
6. `domiciliation.py`: ciclos historicos conservados; solo uno activo por suscripcion.
7. `subscription_period_repair.py`: propuesta historica explicita y aprobada,
   separada de volver a aplicar una venta.
8. Frontend: cotizacion vigente por formulario, metadata serializada en la linea
   nativa por UUID, control de respuestas tardias y de doble envio al ticket.

## Cadena del pago

`Cotizacion backend -> snapshot firmado -> linea UUID -> validacion previa al
pago -> procesamiento nativo Odoo -> aplicacion comercial -> comprobante de
aplicacion -> proyeccion de acceso`.

- La firma incluye empresa, cliente, flujo, producto, plan, fechas e importes.
  La revision del origen detecta cambios entre cotizar y pagar. Se normalizan
  numeros enteros decimales para sobrevivir a la serializacion Python/JavaScript.
- No se sustituye el titular del ticket por un participante. Cambiar de persona,
  producto o empresa requiere una cotizacion que corresponda a esos datos.
- Las lineas se enlazan por UUID, producto y cantidad, no por el primer producto
  coincidente. El JSON es un campo nativo que sobrevive al guardado de borradores.
- El comprobante por linea registra huella, revision y periodo. Reintentar el
  mismo pago no extiende ni reactiva otra vez la suscripcion, aun si ya cerro.
- Una linea historica vinculada no se reproduce automaticamente por encontrar
  hoy su suscripcion cerrada. Un vinculo por si solo tampoco prueba que las fechas
  historicas sean correctas: eso requiere auditoria.
- La cotizacion se valida antes del procesamiento nativo; la aplicacion se
  verifica nuevamente dentro de la transaccion. Una revision obsoleta falla en
  lugar de inventar otra vigencia o aplicar el pago a otra persona.
- Se usa el cursor/entorno de Odoo, bloqueos de filas en orden estable y
  savepoints. No se agregan commits manuales, hilos ni llamadas a dispositivos.
  Los errores de serializacion/deadlock se devuelven al reintento nativo de Odoo.
- En nuevas inscripciones, ademas del bloqueo del titular se genera una version
  MVCC de su fila sin cambiar valores (`write_date = write_date`). Odoo usa
  Repeatable Read: un simple bloqueo no actualiza la foto de otra transaccion
  que ya consulto el historial. Esta escritura hace que una venta concurrente
  del mismo titular reintente con una foto fresca antes de aceptar otra alta.
- Durante el cambio comercial se difiere la proyeccion central. Al final se
  proyecta el resultado. Si esa etapa falla, se conserva el resultado comercial
  y queda un pendiente persistente: no se pide cobrar de nuevo.

La confirmacion bancaria externa y el pago Odoo no son una transaccion distribuida.
Ante respuesta perdida o rechazo posterior del servidor, verificar el ticket y
el terminal antes de intentar otro cargo. No interpretar un error de red como
prueba de que no se cobro.

## Cambios futuros y acceso

- Los cambios futuros guardan la cotizacion y participantes de ese periodo sin
  alterar el paquete actual. La siguiente renovacion toma por defecto el ultimo
  paquete programado y comienza despues del ultimo periodo ya comprado.
- Los cron existentes de acceso/cierre aplican primero los cambios vencidos;
  no se agrega otro cron. El lote inicial tiene un limite de 100 lineas.
- Cada activacion verifica la revision esperada. Si hay conflicto queda en
  `review` con mensaje en la suscripcion, no se aplica a ciegas. Los periodos
  siguientes no saltan sobre una operacion anterior pendiente de revision.
- La ficha informa pagos programados y proyeccion pendiente. Una revision exige
  intervencion administrativa antes de otro cobro, no otra venta para compensar.
- Limite explicito: una conversion legacy a domiciliado pagada pero aun futura
  bloquea otro cobro de esa suscripcion hasta activar el ciclo. No se crea un
  segundo contrato inicial para simular un abono. Los anticipos se pueden elegir
  en la contratacion original. Validar este comportamiento con operacion antes
  de liberar; la cobranza adicional sobre ciclos aun no activados no se implementa.
- El reintento automatico de acceso procesa hasta 100 ordenes y espera al menos
  una hora entre intentos de la misma orden. No vuelve a ejecutar la venta.
- El inicio efectivo de beneficios depende de la ejecucion del cron existente.
  Este cambio no garantiza entrega fisica a las 00:00 exactas. Medir esa latencia
  en staging con la frecuencia real; no modificar frecuencias sin revisarlas.
- No se modifican protocolos SpeedFace, PINs, horarios ni comandos de dispositivos.
  Una proyeccion correcta en Odoo no prueba que el dispositivo haya recibido y
  confirmado los comandos: esa entrega es una comprobacion separada.

## Cobertura de hallazgos

| Hallazgo original | Cambio | Estado de validacion |
| --- | --- | --- |
| H1: reproducir pagos al encontrar origen cerrado | Recibo idempotente y no replay de vinculados legacy | Aislado; ORM pendiente |
| H2: dia residual / fechas de reparacion | Plan destino explicito, periodo persistido y reparacion aprobada | Calendario aislado; ORM pendiente |
| H3: respuestas A/B y cambio de formulario | Tokens de cotizacion y guardas al enviar ticket | JavaScript aislado |
| H4: asociacion aproximada de lineas | UUID exacto y campo JSON nativo | Aislado; POS real pendiente |
| H5: acceso intermedio | Diferimiento central y pendiente de proyeccion durable | Aislado; ORM/dispositivo pendiente |
| H6: fechas recalculadas en vista/navegador | Lectura central del periodo y snapshot backend | Aislado; UI real pendiente |
| H7: borrar cuotas historicas | Ciclos separados, propietario/moneda congelados | Upgrade/ORM pendiente |
| H8: reglas contradictorias | Prorrateo en ambas reinscripciones y reembolso total | Aislado; POS real pendiente |
| H9: falta de regresion integral | Suite standalone y fixtures de integracion preparadas | NO cerrado hasta ejecutarlas en Enterprise |

## Pruebas locales

Ejecutadas: 18 pruebas Python y 13 JavaScript, sin fallos. La prueba de calendario
recorre 720 combinaciones; se revisa sintaxis y referencias globales Python de los
addons. Tambien se comprueba sintaxis JavaScript y `git diff --check`.

```sh
python3 -m unittest discover -s tests/standalone -v
node --test tests/standalone/subscription_quotes.test.mjs
for f in witann_group_subscriptions_pos/static/src/js/*.js; do node --check "$f" || exit; done
git diff --check
```

Python necesita `python-dateutil`. Algunas pruebas ejecutan cuerpos reales de
metodos con colaboradores simulados: NO son pruebas del ORM ni del POS completo.
Se verifico en una imagen Community Odoo 19 la firma `_process_order(order,
existing_order)`, el fixture POS y la disponibilidad de `models.UniqueIndex`.
No se modificaron contenedores o bases existentes para esa inspeccion.

Hay 14 pruebas comerciales de integracion preparadas en
`witann_group_subscriptions_pos/tests/test_subscription_operations.py`, ademas
de las de calendario/precio. Incluyen reintentos, respuesta perdida, historial
cerrado, titular independiente del orden de participantes, dia -> mes, dos
periodos futuros, reembolsos, fallo de proyeccion y ciclos domiciliados.
Los fixtures comerciales crean ordenes y marcan su estado pagado: NO sustituyen
la prueba del terminal, del payload completo `sync_from_ui` ni de concurrencia.
No se ejecutaron porque falta `sale_subscription` Enterprise en este entorno.

## Actualizacion segura de staging

1. Usar una copia desechable de staging para tests automatizados, con el mismo
   Odoo 19 Enterprise y dependencias de produccion. Deshabilitar salida a los
   dispositivos reales y servicios externos en esa copia, sin cambiar PINs.
2. Conservar backup conjunto de base, filestore y commit previo. No mezclar ventas
   reales con la bateria de pruebas. Terminar/revisar tickets pendientes antes
   del upgrade; nunca borrar almacenamiento local con pagos sin sincronizar.
3. Actualizar juntos `witann_group_subscriptions` a `19.0.1.1.57` y
   `witann_group_subscriptions_pos` a `19.0.1.6.0`, reiniciar workers y recargar
   los POS despues de confirmar que las columnas/modelos quedaron disponibles.
4. En la copia desechable, ejecutar upgrade con `--test-enable`,
   `--test-tags /witann_group_subscriptions,/witann_group_subscriptions_pos` y
   `--stop-after-init`. No correr esos tests contra main ni una caja operativa.
5. Confirmar que los contratos domiciliados existentes conservan cuotas,
   propietarios, moneda y saldos; el nuevo indice admite un solo ciclo activo.
   No se hace migracion automatica de pagos o fechas historicas.
6. Los tickets abiertos con cotizacion vieja/no firmada necesitan recotizacion
   si aun no se cobraron. Los ya cobrados se revisan por su UUID, no se revenden.
7. Mantener la version en staging hasta completar la matriz y revisar logs.

## Matriz operativa obligatoria

Registrar por caso: empresa/POS, cliente, UUID de orden/linea, recibo, importes con
IVA, plan, inicio/fin, participantes, estado de aplicacion y acceso esperado/real.
Repetir los casos principales en Santa Monica y El Dorado.

| Caso | Resultado esperado |
| --- | --- |
| Nueva mensual hoy, pasada y futura | Periodo desde fecha elegida, precio normal, acceso solo dentro de vigencia |
| Nueva para persona con historial | Sin opcion de nueva; validacion backend tambien rechaza |
| Diario / quincenal / mes / semestre / anual | Plazo destino exacto, sin heredar DIA ni SEMESTRE anterior |
| Dia -> mes; semestre -> mes | Plan, paquete, fechas y precio del destino coherentes |
| Renovar vigente y por renovar | Conserva lo pagado; no usa descuento del pago anterior |
| Renovar solo -> pareja antes de vencer | Solo conserva beneficios actuales; pareja/participante entra despues |
| Dos renovaciones futuras consecutivas | Sin solapamiento; cada periodo conserva sus participantes y plan |
| Modificar manualmente origen antes de activacion | Revision visible; no reemplazo silencioso ni salto al periodo siguiente |
| Reinscribir pareja/trio -> individual | Solo titular elegido, sin participantes anteriores |
| Reinscribir individual -> pareja/trio | Selector disponible, capacidad validada y participantes correctos |
| Reinscribir participante como titular | Ticket y nueva etapa pertenecen a esa persona, no al titular anterior |
| Reinscribir alineado mismo/diferente paquete a mitad de mes | Ambos proporcionales; inicio real y fin del mes |
| Cambio inmediato de paquete (upsale) | Conserva su regla propia, separado del cambio futuro de renovacion |
| Descuento supervisor 0%, parcial y 100% | Afecta solo ese pago; siguiente cotizacion vuelve al precio normal |
| IVA y posicion fiscal | Importe modal = ticket = pago; revisar incluidos/excluidos |
| Domiciliado alta primer mes y ultimo / consecutivos | Solo cuotas seleccionadas, proporcional e IVA correctos |
| Domiciliado retroactivo, abono parcial y liquidacion | Sin acceso con adeudo; vuelve al corriente sin duplicar cuotas |
| Domiciliado anticipos y nuevo ciclo | Permite adelantar; ciclo anterior conserva cuotas y pagos |
| Legacy domiciliado que renueva | Nuevo ciclo explicito, no deuda historica inventada; no segundo ciclo mientras espera activacion |
| Reembolso parcial de membresia | Rechazado antes de pago; backend tambien lo rechaza |
| Reembolso total y segundo intento | Cancela una vez; segundo reembolso rechazado |
| Reembolso de compra con cambio futuro | No activa despues el cambio cancelado |
| Producto ordinario y devolucion ordinaria | Sin cotizacion de membresia ni bloqueo indebido |
| Cotizacion A lenta despues de B, cerrar/cambiar cliente | No sobrescribe seleccion ni revive formulario |
| Borrador, recargar POS y pagar | UUID/metadata conservados, una aplicacion |
| Doble click, respuesta perdida y reenvio | Una venta aplicada, sin doble plazo ni segundo cobro |
| Dos cajas/workers renuevan simultaneamente | Uno aplica; otro recotiza/revisa, no dos aplicaciones de la misma revision |
| Dos cajas inscriben al mismo cliente nuevo | Una sola alta; la segunda ve historial despues del reintento transaccional |
| Fallo de proyeccion de acceso | Pago/periodo conservados; pendiente visible; retry no extiende fechas |
| Ultimo dia, despues de 18:00, medianoche y primer dia futuro | Limites locales correctos sin desplazar vigencias por UTC |
| Multisede, horario, bloqueo, manual y participantes | Conserva origen/empresa y restricciones; no confundir acceso manual |
| Abrir puerta, resincronizar, WellHub, TotalPass | Botones conservados y bitacora correcta |
| Facturacion e informacion de producto | Restricciones POS existentes conservadas |
| Auditoria historica y dry_run dirigido | Sin escrituras; fecha/plazo propuestos revisables antes de aprobar |

## Criterio de salida y recuperacion

No promover a main hasta: upgrade limpio, tests Enterprise aprobados, matriz
manual con evidencia, concurrencia de dos workers y recuperacion de respuesta
perdida verificadas. Confirmar entrega a un dispositivo de prueba, no asumirla
por el indicador verde de Odoo. Vigilar pendientes/revisiones y duracion del cron.

El rollback de staging es restaurar base+filestore+codigo previos de esa copia,
no desinstalar addons ni bajar solo el codigo despues de generar operaciones
programadas. No borrar recibos de aplicacion ni cuotas para "volver a intentar".
Un eventual rollback productivo requiere revisar las ventas posteriores al
despliegue; no restaurar una base antigua perdiendo cobros reales.

La reparacion masiva por inferencia queda deshabilitada. La API dirigida requiere
plan, inicio historico y digest de la propuesta; una aprobacion queda invalidada
si cambia la suscripcion o el pago. No se ejecuto ninguna reparacion de datos.

## 2026-11-26 - Fotos estables y recuperacion multiple, solo staging

- Access API `19.0.2.0.89`, WGS POS `19.0.1.6.28`; base WGS sin cambio
  (`19.0.1.1.63`). Gateway staging `0.2.2`, desarrollado en copia aislada.
- Causa: recomprimir por puerta alteraba la foto y las huellas ya selladas. Se
  normaliza una vez por persona antes de crear los destinos; JPEG canonico
  sin metadatos se conserva byte a byte. Se rechazan JPEG truncados, incluso
  cuando Pillow se ejecuta en modo tolerante. Se eliminan EXIF/ICC/comentarios.
- Protocolo v2 negociado con endpoint autenticado: ventana de cola acotada a
  45 minutos y ejecucion maxima de 10 minutos desde admision al presupuesto
  de fotos del gateway. Ambos quedan limitados por el fin local de vigencia.
  El v1 conserva su contrato anterior; respuestas invalidas no degradan a v1.
- No se aumenta el presupuesto de fotos ni se saltan confirmaciones. Un destino
  requiere cuatro IDs distintos con ACK Return=0 del serial correcto. Reenvio
  y reinicio conservan IDs y vencimiento originales. Una autorizacion revocada
  invalida tanto envio como consulta; confirmaciones historicas son inmutables.
- El aplazamiento por capacidad se vuelve elegible al siguiente ciclo sin
  consumir intentos de error ni perder ciclos por desfase de milisegundos.
- Locks con orden comercial: participantes, suscripcion y personas; cursor y
  transaccion normales de Odoo, sin conexiones adicionales persistentes.
- Regresiones locales finales: Odoo 19 Enterprise desechable, 341 pruebas,
  0 fallos y 0 errores; JavaScript 75/75; gateway Go 136/136 con `-race`;
  Python standalone 135/135 (incluidas carreras PostgreSQL) y contratos de
  codigo/plazos/administradores 17/17. Incluyen 9
  personas por 3 puertas, 108 comandos, presupuesto 5 fotos/ciclo, esperas
  virtuales de hasta 40 minutos, metadatos, fotos truncadas, medianoche,
  suspension, horario inactivo, reinicio, idempotencia y compatibilidad v1.
- Validacion web completada en Chrome contra staging: dos lotes consecutivos
  de 27 destinos, 108 ACKs Return=0 cada uno. Solicitudes 11 y 13; contrato
  sintetico `S03663`, 9 participantes, sitio `QA-WGS-RESYNC-V2-20261126`,
  dispositivos ficticios `QA-V2-20261126-DOOR-1`, `-2` y `-3`.
- Con 107/108 ACKs se observaron 26 confirmados y un destino entregado pero
  pendiente; solo al liberar el ultimo ACK aparecieron 27/27 confirmados.
  Segundo lote: 27 confirmados, 0 pendientes, 0 fallidos visibles en el POS.
- Se comprobaron bloqueo de doble solicitud, consulta sin nuevo envio, error
  explicito de foto faltante en los tres destinos de `S03664`, caida temporal
  del gateway sin solicitud incompleta y persistencia de 108 ACKs al reiniciar.
  Los errores RPC ahora muestran el mensaje util de Odoo y no solo el generico
  "Odoo Server Error", con dos regresiones JS especificas.
- Comparacion antes/despues: iguales hashes de las 9 fotos, identidades/PINs,
  plan, inicio, fin, siguiente factura, participantes, lineas, importe y numero
  de tickets POS. No se realizaron ventas ni pagos para estas pruebas.
- Ejemplo de plazo observado en primer lote (UTC): creacion 18:34:26,
  limite global 19:19:27; vencimientos de ejecucion 18:44:45 a 18:46:25,
  correspondientes a admisiones en diferentes ciclos y no a la creacion.
- Build/upgrade via CloudPepper y Apps de staging; versiones instaladas
  verificadas por navegador. Codigo funcional WGS `72cc33e` + `e47d771`;
  gateway `3b2bb91`, binario SHA-256
  `73e120b3a2dc12dc60b21751926d40ceaa0a0c300fbdd620a0d228e2d74f854f`.
- Preparacion QA: se corrigio propietario del directorio nuevo de estado
  (adms, modo 0700). El error inicial fue de ese entorno; no se oculto ni se
  conto como prueba aprobada. Presupuesto 5 fotos/ciclo conservado. Ciclo
  acelerado de 20 s durante pruebas, restaurado a los 60 s originales al final;
  sitio, puertos, binario y archivos de estado de staging siguen aislados.
- Solo fotos sinteticas y ACK iClock simulados. No equivale a reconocimiento
  facial ni paso fisico por un SpeedFace; esa validacion de hardware queda
  pendiente de una autorizacion posterior, no se intenta desde staging.
- Main, produccion, pagos reales, vigencias reales, payroll, importador bancario
  y `outputs/` fuera de alcance y sin cambios.

## 2026-12-01 - Liberacion autorizada de recuperacion v2 a produccion

- Autorizacion explicita del usuario: merge, push, build y upgrade de WGS y
  gateway, sin modificar pagos ni vigencias; `outputs/` excluido.
- WGS: merge selectivo `25d9516`, sobre `a4e8ba3`. Se promovieron exclusivamente
  `72cc33e`, `e47d771`, `f31034b` mediante rama aislada. El diff funcional de
  los tres modulos y sus tests coincide con staging; no se incluyeron los
  cambios pendientes de compras/caja, payroll ni importador bancario.
- Gateway: main avanzo de `56a1448` a `6c56d47`, compilado desde ese main con
  Go 1.25.4, linux/amd64 y CGO deshabilitado. Binario productivo SHA-256:
  `3889a1df94f770c182baff99a3c4af9315d643a2df4f5707d29c74f01e1d34e1`.
- Pruebas repetidas sobre los arboles exactos a liberar: 75 JS aprobadas y
  136 Go con `-race`, sin fallos. Suite ORM previa: 341 aprobadas; no se
  ejecutaron suites, ventas de prueba ni recuperaciones contra produccion.
- Gateway desplegado primero, version `0.2.2`. Binario y estado previo
  respaldados en `/var/backups/adms-server/20261201-v022` (privado, servidor).
  Se conservaron configuracion, cursores, cinco equipos, puertos 8080/8081,
  intervalo 120 s y presupuesto de cinco fotos por ciclo. Sin filtro QA.
- CloudPepper actualizo el repo main productivo de `a4e8ba3` a `25d9516`.
  Respaldo programado completo disponible: 30/nov/2026 23:06, mostrado por
  CloudPepper. No se restauro ninguna base ni se ejecutaron reparaciones.
- Upgrade controlado de solo `access_control_api` y
  `witann_group_subscriptions_pos`, con servicio Odoo detenido brevemente y
  crons deshabilitados en el proceso de upgrade. Base WGS sin upgrade.
- Huellas y conteos antes/despues identicos para: 3,939 ordenes de venta,
  4,377 lineas de venta, 17,681 tickets POS, 30,393 lineas POS, 18,625 pagos,
  3,946 relaciones de participantes, 207 contratos domiciliados y 2,484 cuotas.
  Se compararon planes, fechas, importes, descuentos, estados y vinculos de
  pago; no solo conteos. Evidencia privada en
  `/var/backups/wgs/20261201-resync-v2`, sin exportar valores de clientes.
- Verificacion por ORM y navegador: Access API `19.0.2.0.89`, WGS POS
  `19.0.1.6.28`, base WGS `19.0.1.1.63`, todos instalados. Negociacion
  autenticada de recuperacion devuelve protocolo 2; servicios Odoo/gateway
  activos y HTTP del portal 200. No se emitieron comandos de recuperacion ni
  consultas de inventario fisico durante esta liberacion.
- Las pruebas de reconocimiento/paso fisico no forman parte del despliegue.
  Las notas anteriores de "solo staging" describen la autorizacion anterior;
  esta entrada registra su promocion explicitamente aprobada.
