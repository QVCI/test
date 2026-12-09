# AbarroTec — Análisis y Diseño de Sistemas

> **Proyecto académico:** Análisis y Diseño de Sistemas  
> **Institución:** ESCOM – Instituto Politécnico Nacional  
> **Grupo:** 5CM3  
> **Sistema:** AbarroTec  
> **Estado del documento:** Base de análisis para elaborar los diagramas UML y de arquitectura solicitados.

---

## 1. Descripción general

**AbarroTec** es una aplicación web de punto de venta y administración para una miniempresa con **tres sucursales**, con posibilidad de agregar más mediante configuración. El sistema integra las operaciones habituales de una tienda de abarrotes: ventas, clientes y créditos, productos, inventario, compras, facturación, corte de caja y configuración.

Además, incorpora un **módulo de Inteligencia Artificial (IA)** que analiza información histórica y actual del negocio para detectar productos con bajo inventario, sugerir cantidades de reabastecimiento, identificar productos más y menos vendidos y generar información para reportes financieros. La IA funciona como apoyo a la toma de decisiones: **no confirma ni envía órdenes de compra por su cuenta**; las sugerencias requieren revisión y confirmación del administrador.

El diseño toma como referencia funcional las pantallas de Eleventa Punto de Venta MultiCaja 5.50.4.24, documentadas en las capturas del proyecto. AbarroTec adapta esos comportamientos al contexto y reglas de negocio definidas para el sistema.

## 2. Objetivos del sistema

- Registrar y cobrar ventas de productos de forma controlada.
- Administrar clientes, créditos, abonos y estados de cuenta.
- Mantener el catálogo de productos, sus precios y departamentos.
- Controlar las existencias y los movimientos de inventario por sucursal.
- Administrar proveedores y órdenes de compra.
- Facilitar la recepción de mercancía y la actualización de existencias y costos.
- Realizar cortes de caja y mantener la trazabilidad de los movimientos.
- Emitir y gestionar facturas.
- Proporcionar reportes operativos y financieros.
- Utilizar IA para apoyar el análisis de demanda y el reabastecimiento, conservando la decisión final en manos del administrador.

## 3. Alcance funcional

### 3.1 Módulos

| Módulo | Responsabilidades principales |
|---|---|
| Ventas | Abrir tickets, agregar y quitar artículos, buscar productos, asignar cliente, registrar ventas y cobrar. |
| Clientes y créditos | Registrar clientes, autorizar crédito, establecer límites, consultar estados de cuenta y registrar abonos. |
| Productos | Crear, consultar, modificar y dar de baja productos; administrar departamentos, precios, presentaciones y proveedores asociados. |
| Inventario | Consultar existencias, registrar entradas, ajustes y movimientos, detectar bajo stock y consultar kardex. |
| Compras | Administrar proveedores, compras sugeridas, órdenes de compra y recepción de mercancía. |
| Facturación | Emitir, consultar, imprimir, enviar y solicitar la cancelación de facturas. |
| Corte de caja | Registrar turnos, entradas y salidas de efectivo, calcular el corte y cerrar el turno. |
| Configuración | Administrar usuarios, permisos, sucursales, cajas, formas de pago, impuestos, dispositivos, servicios y respaldos. |
| Inteligencia Artificial | Analizar ventas e inventario, generar predicciones, alertas y sugerencias explicables de compra. |
| Reportes | Consultar ventas, productos, clientes, inventario y resultados financieros por periodo y sucursal. |

### 3.2 Referencia funcional de Eleventa

Las capturas de Eleventa documentan, entre otros, los siguientes comportamientos que sirven como referencia para AbarroTec:

- **Ventas:** captura por código de barras o búsqueda, varios tickets, producto común, mayoreo, entradas y salidas de efectivo, asignación de cliente, ticket pendiente y cobro.
- **Clientes y créditos:** ficha del cliente, autorización de crédito, estado de cuenta y reporte de saldos.
- **Productos:** código de barras, descripción, tipo de venta (unidad, granel o paquete), costo, porcentaje de ganancia, precio de venta, mayoreo y parámetros de inventario.
- **Inventario:** entradas, ajustes, productos bajos, reportes de movimientos y kardex.
- **Compras:** la referencia indica que el módulo debe habilitarse desde Configuración antes de utilizar Compras/Proveedores.
- **Facturas:** consulta por periodo, cliente, folio, subtotal, impuestos, total y estado; impresión, exportación y envío.
- **Corte:** resumen de ventas, ganancia, dinero en caja, formas de pago, entradas, salidas, devoluciones e impuestos.
- **Reportes:** ventas por periodo y ventas por cliente.

La referencia visual no significa que AbarroTec deba copiar toda la implementación interna de Eleventa. Las reglas y alcance definitivos son los descritos en este documento y en los diccionarios del proyecto.

## 4. Actores del sistema

| Actor | Tipo | Responsabilidad / interacción |
|---|---|---|
| Administrador | Primario | Tiene acceso completo; administra usuarios, permisos, productos, proveedores, órdenes, configuración, sucursales y confirma sugerencias de IA. |
| Empleado | Primario | Ejecuta operaciones de punto de venta de acuerdo con sus permisos individuales. |
| Módulo de IA | Actor del sistema / proceso autónomo | Analiza datos, detecta bajo stock, genera predicciones, alertas y recomendaciones. No autoriza compras. |
| Proveedor | Externo | Recibe órdenes de compra y suministra mercancía. |
| SAT/PAC | Externo | Participa en el proceso de timbrado y gestión fiscal de facturas. |
| Cliente | Actor externo / participante del negocio | Puede estar asociado a ventas, crédito, abonos y facturación. En la operación de caja puede no interactuar directamente con la aplicación. |

**Nota para UML:** Administrador y Empleado pueden modelarse como especializaciones de un actor general `Usuario del sistema` si el diagrama requiere generalización de actores. Cliente, Proveedor y SAT/PAC deben mantenerse como actores externos cuando participen directamente en el caso de uso correspondiente.

## 5. Casos de uso

El proyecto identifica los siguientes 19 casos de uso. Se recomienda conservar sus identificadores `CU1`–`CU19` en los diagramas, descripciones y trazabilidad.

| ID | Caso de uso | Actor principal | Resultado esperado |
|---|---|---|---|
| CU1 | Iniciar sesión | Administrador / Empleado | El usuario accede si sus credenciales son válidas y su cuenta está activa. |
| CU2 | Registrar usuario | Administrador | Se registra un usuario con rol y permisos correspondientes. |
| CU3 | Gestionar productos | Administrador | Se crean, consultan, modifican o dan de baja productos y sus datos comerciales. |
| CU4 | Registrar venta | Empleado | Se construye el ticket con los artículos, cantidades y precios correspondientes. |
| CU5 | Cobrar venta | Empleado | Se registra uno o varios pagos, se confirma la venta y se genera el ticket/fólio. |
| CU6 | Cancelar venta o devolver | Empleado autorizado | Se cancela una venta o se registra una devolución con motivo y trazabilidad. |
| CU7 | Registrar cliente | Administrador / Empleado autorizado | Se almacena la información del cliente. |
| CU8 | Registrar abono | Empleado autorizado | Se registra un pago parcial o total y se actualiza el saldo del cliente. |
| CU9 | Gestionar proveedores | Administrador | Se registran y mantienen los datos de proveedores y su relación con productos. |
| CU10 | Generar orden de compra | Administrador | Se crea una orden para un único proveedor con productos asociados a él. |
| CU11 | Recibir mercancía | Administrador / Empleado autorizado | Se registra la recepción, se actualiza inventario y costo y se cambia el estado de la orden. |
| CU12 | Consultar inventario | Administrador / Empleado autorizado | Se consultan existencias, movimientos, kardex y productos bajos. |
| CU13 | Registrar entrada o salida de efectivo | Empleado autorizado | Se registra un movimiento de efectivo con importe y motivo. |
| CU14 | Realizar corte | Empleado / Administrador | Se calcula el resumen del turno y se cierra la caja. |
| CU15 | Emitir y cancelar factura | Administrador / Empleado autorizado | Se emite una factura o se solicita/procesa su cancelación. |
| CU16 | Configurar sistema | Administrador | Se modifican parámetros generales y operativos del negocio. |
| CU17 | Alertar bajo stock y sugerir pedido | Módulo de IA | Se detectan productos bajo el mínimo y se generan alertas y sugerencias. |
| CU18 | Analizar productos más y menos vendidos | Módulo de IA / Administrador | Se obtiene un análisis de comportamiento de ventas por producto. |
| CU19 | Generar reportes financieros | Módulo de IA / Administrador | Se genera información financiera agregada para consulta. |

### 5.1 Relaciones sugeridas entre casos de uso

Estas relaciones son una guía inicial para elaborar el diagrama; deben validarse contra los flujos detallados:

- `CU4 Registrar venta` precede al cobro mediante `CU5 Cobrar venta`.
- `CU6 Cancelar venta o devolver` puede reutilizar la consulta de la venta y sus detalles.
- `CU8 Registrar abono` se relaciona con la consulta del estado de cuenta del cliente.
- `CU10 Generar orden de compra` puede partir de las sugerencias producidas por `CU17`.
- `CU11 Recibir mercancía` actualiza el inventario y el costo de los productos de una orden.
- `CU14 Realizar corte` consolida ventas, pagos, abonos, entradas, salidas y devoluciones del turno.
- `CU15 Emitir y cancelar factura` depende de una venta y de los datos fiscales requeridos.
- `CU17`, `CU18` y `CU19` corresponden al módulo de IA y análisis.

No dibujar `include` o `extend` únicamente porque dos casos estén relacionados: usar `include` cuando el comportamiento incluido sea obligatorio y reutilizable, y `extend` cuando el comportamiento adicional ocurra bajo una condición.

## 6. Reglas de negocio

Las reglas siguientes son las que se encuentran expresamente descritas en los diccionarios y documentos de trabajo. Deben aparecer vinculadas a los casos de uso, clases, operaciones o restricciones que correspondan.

| Regla | Descripción |
|---|---|
| RN1 | Solo el Administrador registra, modifica y da de baja usuarios. |
| RN2 | Los permisos de los empleados son individuales. Una acción sin permiso debe bloquearse y mostrar el mensaje correspondiente. |
| RN3 | El código de barras identifica al producto y no debe duplicarse. |
| RN4 | La venta de Producto Común requiere que la función esté habilitada y que el empleado tenga permiso. |
| RN5 | El precio de venta se calcula a partir del costo y el porcentaje de ganancia. Si queda por debajo del costo, se solicita autorización del Administrador. |
| RN6 | Cada venta cobrada obtiene un folio consecutivo único. Debe existir al menos un ticket abierto durante la operación. |
| RN7 | Al cobrar se descuenta la existencia; al eliminar un artículo antes del cobro, cancelar o devolver, se reintegra la cantidad correspondiente. |
| RN8 | Una venta a crédito requiere un cliente registrado y con crédito autorizado. Una venta sin cliente es de mostrador y no puede cobrarse a crédito. |
| RN9 | El saldo actual más el nuevo importe a crédito no puede exceder el límite autorizado. Un abono no puede superar el saldo pendiente. |
| RN11 | Solo pueden utilizarse las formas de pago habilitadas en Configuración. |
| RN12 | Un cobro puede combinar varias formas de pago; la suma de pagos debe cubrir el total. El cambio se calcula cuando corresponda al efectivo entregado. |
| RN13 | Cancelaciones y devoluciones requieren permiso y motivo; deben registrar usuario, fecha y hora, reintegrar existencias y ajustar el corte. No se permite cancelar ventas de un turno ya cortado. |
| RN14 | Una orden de compra corresponde a un solo proveedor y solo incluye productos que tengan asignado ese proveedor. |
| RN16 | El módulo de Compras debe estar habilitado y contar con los datos de contacto del negocio configurados. |
| RN17 | Al recibir mercancía se incrementa la existencia y se actualiza el precio de costo. No se puede recibir una orden cancelada o ya recibida. |
| RN18 | La facturación requiere datos fiscales completos del cliente y los certificados/credenciales del emisor. |
| RN20 | El corte resume ventas, ganancia, efectivo y operaciones del turno, desglosadas por forma de pago y movimientos relacionados. |
| RN21 | Existe bajo stock cuando la existencia es menor o igual al mínimo. No se genera alerta si el producto no controla inventario o el mínimo es cero. |
| RN22 | La IA analiza y recomienda, pero no ejecuta compras sin confirmación humana. |
| RN23 | Las contraseñas se almacenan mediante hash; nunca en texto plano. |
| RN24 | Los campos obligatorios vacíos deben identificarse visualmente. |
| RN25 | Las salidas de efectivo requieren cantidad y razón; cuando se paga a un proveedor debe registrarse a quién se paga. |
| RN26 | Las operaciones de venta, inventario y compra se asocian a una sucursal. |

**Importante:** La numeración anterior conserva los identificadores disponibles en los documentos. No se deben inventar descripciones para RN10, RN15 o cualquier regla que no esté documentada. Para una entrega formal, completar esos identificadores consultando la especificación íntegra de reglas de negocio.

## 7. Requerimientos no funcionales y restricciones conocidas

Los diccionarios identifican requerimientos no funcionales `RNF1`–`RNF20` relacionados con usabilidad, rendimiento, seguridad, integridad, disponibilidad y trazabilidad. Entre los criterios expresamente descritos se encuentran:

- `RNF5`: validar permisos en el controlador y bloquear las operaciones no autorizadas.
- `RNF6`: proteger las contraseñas mediante hash.
- `RNF14`: permitir agregar sucursales mediante configuración.
- `RNF18`: mantener trazabilidad de operaciones relevantes mediante usuario, fecha y hora.
- `RNF19`: mostrar los datos que sustentan las alertas y recomendaciones de IA.

No se detallan aquí los textos completos de los RNF restantes porque no aparecen íntegros en los archivos de referencia revisados. Deben incorporarse desde la especificación de requerimientos antes de asignarles criterios de aceptación.

## 8. Conceptos principales del dominio

### 8.1 Entidades y clases candidatas

La siguiente lista funciona como punto de partida para el modelo de dominio y los diagramas de clases. No todas las tablas de la base de datos tienen que convertirse automáticamente en clases de dominio.

**Estructura organizacional y seguridad**
- `Sucursal`
- `Usuario`
- `PermisoUsuario`
- `Caja` / `Turno`
- `Configuracion`
- `ConfiguracionUsuario`
- `ConfiguracionCaja`

**Catálogo**
- `Producto`
- `Departamento`
- `Marca`
- `UnidadMedida`
- `PresentacionProducto`
- `CodigoBarrasProducto`
- `ListaPrecio`
- `ProductoPrecioEscala`
- `Impuesto`
- `ProductoImpuesto`
- `ProductoKitComponente`
- `HistorialPrecioCosto`

**Ventas y clientes**
- `Cliente`
- `Venta`
- `DetalleVenta`
- `PagoVenta`
- `Devolucion`
- `Factura`
- `FacturaDetalle`
- `FacturaVentaGlobal`
- `Abono`

**Inventario y compras**
- `Almacen`
- `InventarioStock`
- `LoteInventario`
- `MovimientoInventario`
- `AjusteMermaInventario`
- `TraspasoAlmacen`
- `ConteoFisico`
- `Proveedor`
- `ProductoProveedor`
- `OrdenCompra`
- `DetalleOrdenCompra`
- `PagoCompra`

**Caja y corte**
- `CorteCaja`
- `MovimientoEfectivo`
- `CorteVentasDepartamento`
- `AjusteCorteCerrado`
- `Bitacora`
- `ReciboTurno`
- `PagoReciboTurno`
- `AbonoCreditoTurno`

**Inteligencia Artificial**
- `ModeloIA`
- `VersionModeloIA`
- `EjecucionIA`
- `ParametroIA`
- `SnapshotInventarioDiario`
- `MetricaProducto`
- `MetricaProveedor`
- `PrediccionDemanda`
- `EvaluacionPrediccion`
- `RecomendacionCompra`
- `AlertaInventario`
- `ReglaAsociacion`
- `ReglaAsociacionItem`
- `FeedbackIA`
- `DecisionLog`

### 8.2 Relaciones de dominio relevantes

Las multiplicidades definitivas deben validarse con el esquema SQL seleccionado, pero el dominio permite identificar, al menos, estas relaciones:

- Una `Sucursal` tiene usuarios, cajas/turnos, ventas, inventario y órdenes de compra.
- Un `Usuario` registra ventas, movimientos, ajustes, órdenes y operaciones de caja.
- Un `Departamento` agrupa productos; un producto pertenece a un departamento.
- Un `Producto` puede relacionarse con varios proveedores y un proveedor puede surtir varios productos. `ProductoProveedor` representa esa asociación y puede guardar el código del proveedor, último costo y tiempo de entrega.
- Una `Venta` contiene uno o más `DetalleVenta`; cada detalle corresponde a un producto, cantidad, precio e importe.
- Una `Venta` puede tener un cliente asociado o ser una venta de mostrador.
- Una `Venta` puede liquidarse mediante uno o varios `PagoVenta` (pago mixto).
- Un `Cliente` puede tener ventas a crédito y varios abonos.
- Una `OrdenCompra` corresponde a un proveedor y contiene uno o varios `DetalleOrdenCompra`.
- Una `OrdenCompra` pertenece a una sucursal y es creada por un usuario.
- Una `Recepción` de orden actualiza el inventario y el costo de los productos.
- Una `PrediccionDemanda` corresponde a un producto y a un escenario/periodo de evaluación.
- Una `RecomendacionCompra` se sustenta en métricas y predicciones; requiere confirmación del Administrador para convertirse en orden.
- Un `Turno` pertenece a un usuario y una sucursal; el corte consolida sus movimientos.

### 8.3 Atributos derivados y asociaciones con datos propios

Candidatos útiles para los diagramas avanzados:

- `DetalleVenta.importe` puede derivarse de `cantidad × precioUnitario`.
- `Venta.total` puede derivarse de la suma de importes y ajustes aplicables.
- `OrdenCompra.total` puede derivarse de la suma de sus detalles.
- `Cliente.saldoActual` puede calcularse a partir de cargos y abonos, aunque el diseño actual también lo almacena para consulta/actualización.
- `ProductoProveedor` es una asociación con atributos propios: `codigoProveedor`, `ultimoCosto`, `tiempoEntregaDias`, `esPrincipal` y `fechaUltimaCompra`.
- `PagoVenta` representa cada componente de un pago mixto y contiene forma de pago, monto y referencia de aprobación.
- `DetalleVenta` y `DetalleOrdenCompra` son clases asociativas/entidades de detalle que relacionan un documento con productos y añaden cantidad y valores monetarios.

### 8.4 Clasificación múltiple y clasificación dinámica

Posibles ejemplos de modelado, sujetos a la notación específica del material de clase:

- **Clasificación múltiple:** un producto puede tener una clasificación comercial (unidad, granel o paquete) y una clasificación de control (usa inventario/no usa inventario), además de pertenecer a un departamento y marca. No confundir atributos independientes con herencia múltiple: el diagrama debe justificar que el objeto pertenece simultáneamente a más de una clasificación.
- **Clasificación dinámica:** el estado de una `OrdenCompra` cambia durante su ciclo de vida (`BORRADOR/PENDIENTE`, `ENVIADA`, `RECIBIDA` o `CANCELADA`). También puede ilustrarse el estado de un `Usuario` (`ACTIVO` / `BAJA`) o de una `Venta` (`PENDIENTE`, `COMPLETADA`, `CANCELADA`), si el cambio de clasificación afecta su comportamiento.

## 9. Ciclos de vida y estados relevantes

### 9.1 Orden de compra

Estados documentados:
- `BORRADOR` o `PENDIENTE`: orden creada, todavía no concluida.
- `ENVIADA`: orden enviada al proveedor.
- `RECIBIDA`: mercancía recibida y existencias/costos actualizados.
- `CANCELADA`: orden cancelada.

Restricciones:
- Una orden cancelada no puede recibirse.
- Una orden recibida no puede recibirse nuevamente.
- La orden está asociada a un único proveedor.
- La creación definitiva de una orden sugerida por IA requiere confirmación del Administrador.

### 9.2 Venta

Estados presentes en los modelos de datos:
- `PENDIENTE`: ticket o venta aún no cobrada.
- `COMPLETADA`: venta cobrada.
- `CANCELADA`: venta anulada conforme a permisos y reglas.

La devolución se registra como operación relacionada con una venta cobrada y debe conservar motivo y trazabilidad.

### 9.3 Usuario

- `ACTIVO`: puede iniciar sesión si sus credenciales son válidas.
- `BAJA` / inactivo: no puede iniciar sesión.
- El cambio de estado es responsabilidad del Administrador.

### 9.4 Turno y corte

- Apertura del turno/caja.
- Operación: ventas, abonos, entradas y salidas de efectivo.
- Arqueo y cálculo del corte.
- Registro de diferencias o ajustes autorizados.
- Cierre del turno.

## 10. Procesos y escenarios principales

### 10.1 Escenario: registrar y cobrar una venta

1. El Empleado inicia sesión y accede al punto de venta.
2. El sistema mantiene un ticket abierto.
3. El Empleado agrega productos mediante código de barras o búsqueda.
4. El sistema valida que el producto exista y obtiene precio y disponibilidad.
5. El Empleado puede modificar cantidades, retirar artículos o asignar un cliente.
6. Si se solicita crédito, el sistema valida autorización y límite del cliente.
7. El Empleado inicia el cobro y selecciona una o varias formas de pago habilitadas.
8. El sistema valida que la suma de pagos cubra el total.
9. Se registra la venta, sus detalles y pagos; se asigna un folio consecutivo.
10. Se descuenta inventario cuando el producto lo controla.
11. Se genera/imprime el ticket y se calcula el cambio cuando corresponda.

**Alternativas y excepciones:** producto no encontrado; existencia insuficiente; permiso faltante; cliente sin crédito autorizado; límite de crédito excedido; forma de pago deshabilitada; pago insuficiente; error al persistir la transacción.

### 10.2 Escenario: alerta de bajo stock y orden de compra asistida por IA

1. El proceso de IA consulta los productos y sus existencias.
2. Identifica los productos cuyo inventario es menor o igual al mínimo, excluyendo productos sin control de inventario o con mínimo igual a cero.
3. Analiza métricas de ventas, demanda y datos de proveedores.
4. Genera una alerta y una recomendación de compra explicable.
5. El Administrador revisa la sugerencia y decide si la confirma.
6. Si la confirma, se genera una orden de compra pendiente para un solo proveedor.
7. La orden se envía por correo o se imprime.
8. Al recibir la mercancía, se verifica la orden, cantidades y estado de los productos.
9. El sistema incrementa existencias, actualiza el costo y marca la orden como recibida.

**Regla esencial:** la IA recomienda; el Administrador autoriza. No existe compra automática sin confirmación humana.

### 10.3 Escenario: realizar corte de caja

1. El empleado solicita el corte de su turno.
2. El sistema reúne ventas, pagos, abonos, entradas, salidas y devoluciones.
3. Calcula totales y desgloses por forma de pago.
4. Compara el efectivo esperado con el efectivo contado.
5. Si hay diferencias, aplica el flujo de autorización/registro que corresponda.
6. Genera el resumen, permite imprimirlo y cierra el turno.

### 10.4 Escenario: recibir mercancía

1. El usuario localiza la orden por número o proveedor.
2. El sistema valida que exista y que no esté cancelada ni recibida.
3. Se verifican cantidades y estado de la mercancía.
4. Se registra la recepción.
5. Se incrementa la existencia y se actualiza el costo de compra.
6. La orden cambia a `RECIBIDA`.

## 11. Arquitectura y tecnologías

La tabla de tecnologías entregada para el proyecto establece la siguiente propuesta:

| Componente | Tecnología | Versión indicada |
|---|---|---:|
| Base de datos | MySQL | 8.0.46 |
| Frontend | React | 18 |
| Backend | Node.js | 24 |
| Framework backend | Express | 5.3 |
| Módulo de Inteligencia Artificial | Python (otro grupo) | 3.13 |
| Control de versiones | GitHub | 2.56 |
| Despliegue web | Docker (propuesta) | 29.10.0 |
| Diagramas | StarUML | 6.3.1 |
| Diagramas / documentación | Microsoft Visio 365 institucional | — |
| Comunicación de equipo | Discord, WhatsApp, Zoom, Teams | — |

**Vista lógica de alto nivel:**

```text
[Administrador / Empleado / Cliente]
                |
                v
        [Frontend React]
                |
          HTTP / API
                |
                v
       [Backend Node.js]
            [Express]
          /           \
         v             v
    [MySQL]      [Módulo IA]
                  [Python]
                     |
                     v
             [Análisis / alertas /
              predicciones / sugerencias]

[Backend] ---- [SAT/PAC]       (servicio externo de facturación)
[Backend] ---- [Correo]        (envío de órdenes y notificaciones)
```

La comunicación exacta entre backend y módulo de IA (API, proceso programado, cola u otro mecanismo) debe confirmarse con el equipo de implementación. No asumir un protocolo no especificado.

### 11.1 Contenedores candidatos

Para el diagrama de contenedores se pueden representar, como mínimo, los siguientes elementos lógicos:

- Aplicación web React (interfaz de usuario).
- API REST Node.js / Express (lógica de negocio y autorización).
- Base de datos MySQL (persistencia).
- Servicio o proceso de IA Python (predicción y análisis).
- Servicio externo SAT/PAC para timbrado fiscal.
- Servicio de correo para envío de órdenes/notificaciones.
- Navegador web del Administrador y Empleado como clientes de la aplicación.

### 11.2 Despliegue propuesto

Docker aparece como tecnología propuesta para el despliegue web. El diagrama de despliegue debe mostrar nodos y artefactos de acuerdo con la infraestructura que finalmente se acuerde. Mientras no se confirme el ambiente real, marcarlo como **propuesta** y no como infraestructura ya implementada.

## 12. Persistencia y modelo de datos

El repositorio contiene varios scripts SQL de trabajo, entre ellos:

- `abarrotec_borrador.sql`
- `abarrotec_v5.sql`
- `abarrotec_ia.sql`
- `abarrotec_reportes.sql`
- `producto.sql`
- `inventario.sql`
- `credito.sql`
- `mod_corte.sql`

Estos archivos representan versiones y módulos de diseño de la base de datos. **No deben mezclarse automáticamente como si fueran un único esquema final**, porque algunos scripts repiten entidades con estructuras diferentes. Antes de generar el diagrama físico de clases/ER o el diagrama de código, el equipo debe declarar cuál es la versión canónica y resolver las diferencias.

El diccionario de datos y de términos de IA se encuentra en `docs/diccionarios/`.

## 13. Guía para elaborar los diagramas solicitados

Esta sección concentra la información de partida y el enfoque sugerido para cada entregable. Los diagramas deben usar nombres consistentes con los casos de uso, reglas y clases definidos arriba.

| # | Diagrama solicitado | Contenido que debe reflejar en AbarroTec |
|---:|---|---|
| 1 | Patrón de análisis de escenarios (fig. 2-3) | Escenarios de venta, reabastecimiento y corte: actor, condición inicial, flujo principal, alternativas, resultado y reglas aplicables. |
| 2 | Diagrama de Casos de Uso | Actores del apartado 4 y los 19 casos de uso del apartado 5, con límites del sistema y relaciones `include`/`extend` justificadas. |
| 3 | Diagrama de clases con navegabilidad, generalización, multiplicidad, reglas de negocio y conceptos avanzados (fig. 4-1) | Clases de dominio del apartado 8; asociaciones, multiplicidades, roles, navegabilidad, restricciones y generalizaciones justificadas. |
| 4 | Tarjeta Clase-Responsabilidad-Colaboración (CRC, fig. 4-4) | Tarjetas para `Venta`, `DetalleVenta`, `Producto`, `Cliente`, `PagoVenta`, `OrdenCompra`, `Proveedor`, `InventarioStock`, `Turno` y `ModuloIA`, según responsabilidades. |
| 5 | Diagrama de clases de clasificación múltiple (fig. 5-1) | Un producto con clasificaciones simultáneas de comercialización, control de inventario y organización de catálogo; distinguir clasificación de atributos simples. |
| 6 | Diagrama de clases de clasificación dinámica (fig. 5-2) | Cambio de estado/clasificación de `OrdenCompra`, `Venta` o `Usuario` durante el ciclo de vida, según la notación del libro. |
| 7 | Diagrama de clases de asociaciones y atributos derivados (fig. 5-5) | `ProductoProveedor`, `DetalleVenta`, `DetalleOrdenCompra`, importes, totales y saldo derivado/almacenado. |
| 8 | Diagrama de clases de asociación calificada (fig. 5-10) | Asociación cualificada para localizar productos por código de barras/SKU, o para identificar un detalle dentro de una orden, si la semántica del calificador corresponde. |
| 9 | Diagrama de asociación (fig. 5-11) | Asociación `Producto`–`Proveedor` con sus extremos y objetos relacionados; también puede utilizarse `Venta`–`Cliente` si el ejemplo requiere objetos de asociación. |
| 10 | Promoción de una clase de asociación a clase completa (fig. 5-12) | Promover `ProductoProveedor` o `PagoVenta` a clase completa porque la relación tiene atributos y comportamiento propios. |
| 11 | Diagrama de secuencia por cada caso de uso (fig. 6-1) | Elaborar un diagrama de secuencia para cada `CU1`–`CU19`. Incluir actor, interfaz/vista, controlador, servicio/modelo, entidades/BD y servicios externos cuando apliquen. |
| 12 | Diagrama de secuencia (fig. 6-3) | Secuencia detallada de un proceso representativo, recomendado: registrar y cobrar venta (DS-01), con fragmentos `alt`, `loop` y manejo de excepciones. |
| 13 | Diagrama de paquetes avanzados (fig. 7-2) | Paquetes `Presentacion`, `Autenticacion`, `Ventas`, `ClientesCreditos`, `Catalogo`, `Inventario`, `Compras`, `Facturacion`, `CorteCaja`, `Reportes`, `IA`, `Persistencia` e `Integraciones`. |
| 14 | Diagrama de estados (fig. 8-1) | Ciclo de vida de una `OrdenCompra` o `Venta`, con estados inicial/final, transiciones y eventos. |
| 15 | Diagrama de estados con superestados (fig. 8-3) | Agrupar estados relacionados del ciclo de una orden (por ejemplo, en preparación, activa y finalizada) sin perder las transiciones concretas. |
| 16 | Diagrama de estados concurrentes (fig. 8-5) | Modelar regiones concurrentes de un `Turno`: actividad de ventas/pagos y movimientos de efectivo/abonos, sincronizadas al momento del corte. Justificar que son actividades concurrentes del mismo objeto. |
| 17 | Diagrama de actividades (fig. 9-1) | Flujo de registrar y cobrar venta, desde la captura de artículos hasta la emisión del ticket. |
| 18 | Diagrama de actividades de carriles (fig. 9-5) | Proceso de reabastecimiento con carriles para Módulo IA, Administrador, Sistema/Backend y Proveedor. |
| 19 | Diagrama descompuesto de actividades (fig. 9-6) | Descomponer la actividad `Generar orden de compra` o `Registrar venta` en subactividades y acciones internas. |
| 20 | Diagrama descompuesto de emplazamiento (fig. 10-1; verificar término exacto) | El nombre recibido como “eplazamiento” parece contener un error tipográfico. Confirmar el concepto exacto en el libro antes de elaborarlo. Si se refiere a emplazamiento/despliegue, representar nodos, artefactos y conexiones físicas. |
| 21 | Modelado de dominio de AbarroTec (fig. 11-1) | Modelo conceptual del negocio con Producto, Venta, Cliente, Proveedor, OrdenCompra, Inventario, Sucursal, Usuario, Turno, Pago y Factura, sin detalles de implementación innecesarios. |
| 22 | Diagrama de objetos de un escenario de venta (fig. 11-2) | Instancias concretas ilustrativas: `venta01:Venta`, `cliente01:Cliente`, `detalle01:DetalleVenta`, `producto01:Producto`, `pago01:PagoVenta` y `cajero01:Usuario`. |
| 23 | Diagrama de código | Organización de componentes/código conforme a React, Node.js/Express, Python y acceso MySQL. Debe corresponder al código real disponible. |
| 24 | Diagrama de contenedores | Frontend React, API Node/Express, base MySQL, módulo IA Python, navegador y servicios externos. |
| 25 | Diagrama dinámico | Comportamiento en ejecución de un escenario: venta/cobro o alerta IA → confirmación del Administrador → orden de compra. Aclarar qué notación dinámica solicita la materia. |
| 26 | Diagrama de implementación | Asignación de artefactos de software a nodos/ambientes de ejecución; distinguir propuesta de despliegue de implementación confirmada. |
| 27 | Diagrama de despliegue | Nodos físicos/virtuales, contenedores Docker propuestos, conexiones y servicios externos, de acuerdo con la infraestructura final. |

> **Observación sobre la lista:** se enumeraron 27 entregables al separar cada elemento recibido. El enunciado original menciona “diagrama descompuesto de eplazamiento”; debe verificarse el nombre exacto y si es distinto del diagrama de despliegue/implementación, para evitar entregar dos diagramas equivalentes o interpretar mal la figura 10-1.

## 14. Patrones para diagramas de secuencia

Para mantener consistencia, se propone el siguiente patrón de líneas de vida:

```text
Actor
  |
  v
Vista / Interfaz
  |
  v
Controlador
  |
  v
Servicio / Modelo
  |
  v
Entidad / Repositorio / MySQL
  |
  v
Servicio externo (cuando aplique)
```

Los nombres concretos deben adaptarse al diseño real. No es obligatorio que todas las secuencias tengan todos los participantes.

### 14.1 Secuencias prioritarias ya identificadas

**DS-01 — Registrar y cobrar venta (CU4 + CU5)**
- Captura de artículos y cantidades.
- Validación de producto, precio, permisos y existencia.
- Asociación opcional de cliente.
- Validación de crédito si aplica.
- Registro de pagos (incluido pago mixto).
- Asignación de folio consecutivo.
- Persistencia atómica de venta, detalles y pagos.
- Descuento de inventario.
- Emisión del ticket.

**DS-02 — Alertar bajo stock y generar orden con IA (CU17 + CU10)**
- Ejecución programada del proceso de IA.
- Consulta de existencias y métricas.
- Identificación de productos bajo mínimo.
- Generación de predicción/recomendación y explicación.
- Notificación al Administrador.
- Confirmación o rechazo.
- Creación de orden pendiente únicamente si se confirma.

**DS-03 — Realizar corte de caja (CU14)**
- Solicitud de corte.
- Consulta de ventas y movimientos del turno.
- Cálculo de totales y desglose por forma de pago.
- Captura/comparación del efectivo contado.
- Registro de diferencia y autorización, cuando aplique.
- Generación del corte y cierre del turno.

## 15. Reglas de consistencia para todos los diagramas

1. Mantener los identificadores `CU`, `RN`, `RNF`, `RF` y `DS` cuando estén definidos.
2. Usar los mismos nombres de clases y atributos en diagramas de clases, secuencia, actividad y objetos.
3. No representar a la IA como autoridad que compra o envía órdenes automáticamente.
4. Diferenciar `Venta` de `Ticket`: el ticket es la cuenta abierta antes del cobro; la venta cobrada es el registro definitivo.
5. Diferenciar `Producto` de `DetalleVenta`: el detalle conserva cantidad y precio aplicado en una operación concreta.
6. Modelar `ProductoProveedor` como relación con atributos propios, no como una relación muchos-a-muchos sin información.
7. Considerar que una venta puede no tener cliente asignado.
8. Considerar pagos mixtos: una venta puede tener varios registros de pago.
9. Relacionar las operaciones con sucursal y usuario para conservar trazabilidad.
10. Distinguir estados válidos de `Venta`, `OrdenCompra`, `Usuario` y `Turno`.
11. Colocar reglas de negocio como restricciones o notas UML cuando afecten multiplicidades, transiciones o condiciones.
12. No asumir que todas las tablas de todos los scripts SQL pertenecen al mismo esquema final.
13. Marcar como **propuesta** cualquier componente que no esté confirmado en la implementación.
14. Evitar multiplicidades contradictorias entre el modelo de dominio y el esquema SQL elegido.

## 16. Organización sugerida del repositorio

```text
AbarroTec/
├── README.md
├── database/
│   ├── abarrotec_v5.sql
│   ├── abarrotec_ia.sql
│   └── ...
├── docs/
│   ├── diccionarios/
│   │   ├── MIA_diccionario_datos.md
│   │   └── MIA_diccionario_terminos.md
│   ├── requerimientos/
│   ├── escenarios/
│   ├── casos-de-uso/
│   ├── uml/
│   │   ├── 01-escenarios/
│   │   ├── 02-casos-de-uso/
│   │   ├── 03-clases/
│   │   ├── 04-secuencia/
│   │   ├── 05-actividades/
│   │   ├── 06-estados/
│   │   ├── 07-paquetes/
│   │   └── 08-arquitectura/
│   └── referencias/
├── frontend/
├── backend/
└── ia/
```

La estructura es una recomendación documental; no implica que todas esas carpetas o módulos ya existan en el repositorio.

## 17. Fuentes y documentos de referencia

- **Capturas de Eleventa para Abarrotec:** referencia de las pantallas y flujos de Ventas, Clientes, Productos, Inventario, Compras, Facturas, Corte y Reportes.
- **Documento de tecnologías y diagramas:** MySQL, React, Node.js, Express, Python, GitHub, Docker (propuesta), StarUML y Visio.
- **Diccionario de términos:** definiciones de actores, casos de uso, reglas de negocio y conceptos del dominio.
- **Diccionario de datos:** atributos, tipos y restricciones de las entidades.
- **Scripts SQL:** propuestas de persistencia de los módulos de punto de venta, inventario, crédito, corte, reportes e IA.

## 18. Pendientes antes de cerrar los diagramas

- [ ] Confirmar el script SQL que será la versión definitiva del esquema.
- [ ] Recuperar y anexar el texto completo de RF1–RF30, RN1–RN26 y RNF1–RNF20.
- [ ] Validar los nombres exactos y alcance de las figuras 10-1 y 11-1/11-2 con el libro.
- [ ] Confirmar si `Cliente` interactúa directamente con el sistema o solo es registrado por el Empleado.
- [ ] Definir la comunicación real entre Backend y módulo IA.
- [ ] Confirmar el proveedor/API de timbrado SAT/PAC y el servicio de correo.
- [ ] Definir infraestructura real de despliegue y qué elementos se ejecutarán en Docker.
- [ ] Establecer multiplicidades y navegabilidad definitivas con base en el modelo de datos canónico.
- [ ] Elaborar una secuencia para cada uno de los 19 casos de uso.
- [ ] Verificar que todos los diagramas mantengan trazabilidad con los mismos casos de uso y reglas de negocio.

---

**AbarroTec — Documento base para análisis, modelado UML y diseño de arquitectura.**
