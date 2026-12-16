# Requerimientos - Integración de Proveedores por API - Construplaza

## Tabla de Contenidos
1. [Introducción](#introducción)
2. [Cómo usa Construplaza la API](#cómo-usa-construplaza-la-api)
3. [Requisitos generales](#requisitos-generales)
4. [Fases del Proyecto](#-fases-del-proyecto)
   - [Fase 1 - Consultar Existencia, Costos y Datos del Producto](#-fase-1---consultar-existencia-costos-y-datos-del-producto)
     - [1.1 - Datos del producto](#11---datos-del-producto)
   - [Fase 2 - Cargar Pedidos u Órdenes](#-fase-2---cargar-pedidos-u-órdenes)
     - [2.1 - Consultar el pedido por nuestra orden de compra](#21---consultar-el-pedido-por-nuestra-orden-de-compra)
     - [2.2 - Obtener Factura](#22---obtener-factura)
5. [Manejo de Errores](#manejo-de-errores)
6. [Operación y cierres](#operación-y-cierres)
7. [Ambiente de Pruebas](#-ambiente-de-pruebas)
8. [Seguridad](#seguridad)
9. [Lista de verificación para el proveedor](#lista-de-verificación-para-el-proveedor)
10. [Autor](#autor)
11. [Bitácora de Documentación](#bitácora-de-documentación)

## Introducción

Construplaza compra a sus proveedores de forma automática: valida existencias y precios contra la API del proveedor, coloca la orden de compra por API y la confirma cuando el proveedor la factura. Con la misma API mantiene al día los datos de los productos del proveedor en Odoo y en la tienda en línea, sin cargar archivos a mano.

Este documento describe lo que la API del proveedor debe ofrecer para integrarse a ese proceso. La integración tiene dos fases:

- **Fase 1:** consultar existencia, costos y datos del producto de los artículos.
- **Fase 2:** cargar el pedido, consultarlo y obtener su factura.

Las dos son necesarias para que un proveedor quede integrado.

## Cómo usa Construplaza la API

Conocer el uso esperado ayuda al proveedor a dimensionar su API:

| Proceso | Qué consulta | Frecuencia aproximada |
| :--- | :--- | :--- |
| Actualización del catálogo | Existencia y precio de los artículos homologados (Fase 1) | Varias veces al día |
| Actualización de datos del producto | Datos de los artículos que cambiaron desde la última consulta (1.1) | Una vez al día |
| Envío de órdenes | Existencia y precio de los artículos de cada orden (Fase 1), consulta de si el pedido ya existe (2.1) y creación del pedido (Fase 2) | Cada 15 a 20 minutos, solo si hay órdenes nuevas |
| Confirmación de órdenes | Facturas de cada pedido enviado y todavía sin facturar (2.2) | Cada hora |

Las órdenes se procesan de una en una. Si la API tiene límites de solicitudes por minuto, el proveedor debe indicarlos.

## Requisitos generales

- **HTTPS y JSON** en todas las solicitudes y respuestas.
- **Un mismo código de artículo (SKU) en todos los endpoints.** Construplaza homologa sus artículos contra ese código. Si el proveedor maneja más de un código por artículo, debe indicar cuál es el que se usa en la API.
- **Cantidades enteras.** Construplaza nunca envía cantidades con decimales; la API debe expresar existencias, cantidades de pedido y cantidades facturadas en una unidad que permita cantidades enteras.
- **La misma unidad en todos los endpoints.** Existencia, precio, cantidad pedida y cantidad facturada deben estar en la misma unidad de venta del artículo. Si un artículo se vende por empaque (caja, rollo, carrete), la API debe decir cuántas unidades trae el empaque y si el precio es por unidad o por empaque.
- **Fechas** en formato ISO 8601 (`2026-11-24T10:30:00-06:00`).
- **Montos** con punto decimal y sin separador de miles.

## 🔄 Fases del Proyecto

### 🔵 Fase 1 - Consultar Existencia, Costos y Datos del Producto

**Descripción:**
Consultar la existencia y el costo actualizados de los artículos, tanto para mantener el catálogo al día como para validar cada orden antes de colocarla. La Fase 1 incluye también los datos del producto (sección 1.1), con los que Construplaza mantiene al día Odoo y la tienda en línea.

**Existencia y costo por artículo:**

| Parámetro | Tipo | Requerido | Ejemplo | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sku` | `string` | Sí | `"PRU01"` | Código del artículo en el proveedor |
| `descripcion` | `string` | Sí | `"Cable THHN 12 AWG negro"` | Descripción del artículo |
| `precio` | `decimal` | Sí | `21843.00` | Precio unitario **sin impuestos**, ya con descuentos aplicados |
| `moneda` | `string` | Sí | `"CRC"` o `"USD"` | Moneda del precio |
| `impuesto` | `string` | Sí | `"13%"` | Tarifa de IVA del artículo |
| `unidadVenta` | `string` | Sí | `"UND"`, `"M"`, `"CAJA"` | Unidad en que se expresan precio, existencia y cantidad |
| `unidadesPorEmpaque` | `int` | Sí | `1`, `20`, `500` | Cantidad mínima que despacha el proveedor; los pedidos deben ser múltiplo de este valor |
| `existencia` | `int` o `null` | Sí | `0`, `1`, `20` | Existencia disponible en `unidadVenta`. `null` solo si el proveedor no reporta existencias; `0` significa que no hay |
| `bodega` | `string` | Si aplica | `"1"` | Bodega de la existencia, si el proveedor tiene varias |
| `activo` | `boolean` | Sí | `true` | `false` si el artículo está descontinuado o no se puede pedir |

**Reglas:**
- Un artículo sin precio debe venir con `precio` en `null` y no en `0`.
- Si la existencia es por bodega, debe venir un registro por bodega, o una lista de bodegas por artículo.
- La consulta debe permitir **una lista de SKUs** (para validar una orden) y **el catálogo completo**, paginado si es grande. Si es paginado, hay que documentar cómo se pide la página siguiente.

**Ejemplo de respuesta:**

```json
[
  {
    "sku": "PRUEBA01",
    "descripcion": "ARTICULO PRUEBA",
    "precio": 3239.00,
    "moneda": "CRC",
    "impuesto": "13%",
    "unidadVenta": "UND",
    "unidadesPorEmpaque": 1,
    "existencia": 10,
    "bodega": "4",
    "activo": true
  },
  {
    "sku": "PRUEBA02",
    "descripcion": "CABLE PRUEBA CARRETE 500 M",
    "precio": 0.4977,
    "moneda": "USD",
    "impuesto": "13%",
    "unidadVenta": "M",
    "unidadesPorEmpaque": 500,
    "existencia": 2000,
    "bodega": "2",
    "activo": true
  }
]
```

**Descripción gráfica:**

![Fase 1 - Descripción](Documentacion/fase1.png)

#### 1.1 - Datos del producto

La información del producto que Construplaza publica en Odoo y en la tienda en línea: descripción, códigos de barras, especificaciones, medidas, imágenes y documentos. Usa el mismo `sku` de la Fase 1.

Puede ser el mismo endpoint de existencia y costo o uno aparte. Como estos datos cambian poco y pesan más (imágenes y documentos), se recomienda un endpoint aparte que permita traer solo lo que cambió.

**Datos del producto por artículo:**

| Parámetro | Tipo | Requerido | Ejemplo | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sku` | `string` | Sí | `"PRU01"` | Código del artículo, igual al de la Fase 1 |
| `marca` | `string` | Sí | `"MARCA PRUEBA"` | Marca del artículo |
| `descripcionLarga` | `string` | Sí | `"Bombillo LED de 9 W, luz cálida"` | Descripción comercial completa, para la tienda en línea |
| `codigoBarras` | `string` | Si existe | `"1234567890128"` | EAN-13 o UPC-A de la unidad de venta, solo dígitos |
| `codigoBarrasCaja` | `string` | Si existe | `"11234567890125"` | Código de barras de la caja, si es distinto del de la unidad |
| `especificaciones` | `array` | Si aplica | Ver ejemplo | Especificaciones técnicas, cada una con `nombre`, `valor` y `unidad` |
| `peso` | `decimal` | Sí | `0.06` | Peso de una `unidadVenta`, en kilogramos |
| `medidas` | `object` | Sí | `{ "alto": 11.2, "ancho": 6.0, "largo": 6.0 }` | Medidas de una `unidadVenta`, en centímetros |
| `unidadesPorCaja` | `int` | Si aplica | `50` | Unidades que trae la caja del proveedor. Puede ser distinta de `unidadesPorEmpaque` |
| `imagenes` | `array` | Sí | Ver ejemplo | URLs de las imágenes del producto en buena resolución, JPG o PNG. La primera es la principal |
| `documentos` | `array` | Si existen | Ver ejemplo | Fichas técnicas, manuales y certificaciones en PDF, cada uno con `tipo` (`ficha`, `manual` o `certificacion`) y `url` |
| `estado` | `string` | Sí | `"activo"` | `activo` o `descontinuado` |
| `reemplazo` | `string` o `null` | Si aplica | `"PRU03"` | SKU que reemplaza al artículo descontinuado |
| `fechaActualizacion` | `string` | Sí | `"2026-12-09T15:20:00-06:00"` | Última vez que cambió cualquiera de estos datos |

**Especificaciones técnicas:**
Las especificaciones dependen del tipo de artículo. El proveedor debe enviar las que tenga, con el nombre y la unidad siempre iguales para el mismo dato. Por ejemplo, en iluminación: potencia (W), flujo luminoso (lm), temperatura de color (K), voltaje (V), base o casquillo, grado de protección IP y vida útil (h).

**Reglas:**
- La consulta debe permitir **solo los artículos que cambiaron desde una fecha** (por ejemplo, un parámetro `desde` comparado con `fechaActualizacion`), además de **una lista de SKUs** y **el catálogo completo**, paginado si es grande.
- Un artículo descontinuado **no desaparece de la respuesta**: sigue viniendo con `estado` en `descontinuado`, con su `reemplazo` si lo tiene, y con `activo` en `false` en la existencia y costo.
- Las URLs de imágenes y documentos deben ser **estables y accesibles** desde los servidores de Construplaza, sin vencimiento o con la vigencia documentada. Si cambia una imagen o un documento, cambia `fechaActualizacion`.
- El peso va en kilogramos y las medidas en centímetros. Cada especificación lleva su unidad explícita.

**Ejemplo de respuesta:**

```json
[
  {
    "sku": "PRUEBA01",
    "marca": "MARCA PRUEBA",
    "descripcionLarga": "Bombillo LED de 9 W, luz cálida",
    "codigoBarras": "1234567890128",
    "codigoBarrasCaja": "11234567890125",
    "especificaciones": [
      { "nombre": "Potencia", "valor": "9", "unidad": "W" },
      { "nombre": "Flujo luminoso", "valor": "806", "unidad": "lm" },
      { "nombre": "Temperatura de color", "valor": "3000", "unidad": "K" },
      { "nombre": "Voltaje", "valor": "120", "unidad": "V" },
      { "nombre": "Base", "valor": "E27", "unidad": null },
      { "nombre": "Grado de protección", "valor": "IP20", "unidad": null },
      { "nombre": "Vida útil", "valor": "15000", "unidad": "h" }
    ],
    "peso": 0.06,
    "medidas": { "alto": 11.2, "ancho": 6.0, "largo": 6.0 },
    "unidadesPorCaja": 50,
    "imagenes": [
      "https://proveedor.example.com/img/PRUEBA01-1.jpg",
      "https://proveedor.example.com/img/PRUEBA01-2.jpg"
    ],
    "documentos": [
      { "tipo": "ficha", "url": "https://proveedor.example.com/docs/PRUEBA01-ficha.pdf" },
      { "tipo": "certificacion", "url": "https://proveedor.example.com/docs/PRUEBA01-certificado.pdf" }
    ],
    "estado": "activo",
    "reemplazo": null,
    "fechaActualizacion": "2026-12-09T15:20:00-06:00"
  }
]
```

### 🔵 Fase 2 - Cargar Pedidos u Órdenes

**Descripción:**
Colocar por API el pedido de una orden de compra de Construplaza, con las cantidades y precios ya validados en la Fase 1.

**Datos a Enviar:**

| Parámetro | Tipo | Requerido | Descripción |
| :--- | :--- | :--- | :--- |
| `ordenCompra` | `string` | Sí | Número de orden de compra de Construplaza. Es único: el proveedor debe rechazar una segunda orden con el mismo número |
| `fecha` | `string` | Sí | Fecha de la orden de compra |
| `entrega` | `object` | Sí | Bodega o dirección de destino y modalidad (`"entrega"` o `"retira"`) |
| `lineas` | `array` | Sí | Una por artículo |
| `lineas[].sku` | `string` | Sí | Código del artículo, igual al de la Fase 1 |
| `lineas[].cantidad` | `int` | Sí | Cantidad entera en `unidadVenta`, múltiplo de `unidadesPorEmpaque` |
| `lineas[].precio` | `decimal` | Sí | Precio unitario sin impuestos que espera Construplaza |
| `lineas[].bodega` | `string` | Si aplica | Bodega del proveedor de la que sale el artículo |
| `observaciones` | `string` | No | Instrucciones especiales de entrega o manejo |

**Ejemplo de Cuerpo de Solicitud:**

```json
{
  "ordenCompra": "P0001",
  "fecha": "2026-11-24",
  "entrega": { "destino": "Bodega central", "modalidad": "entrega" },
  "lineas": [
    { "sku": "PRUEBA01", "cantidad": 2, "precio": 3239.00 },
    { "sku": "PRUEBA02", "cantidad": 1000, "precio": 0.4977 }
  ],
  "observaciones": ""
}
```

**Respuesta:**
La respuesta debe traer el **número de pedido del proveedor**, que Construplaza guarda para consultar la factura:

```json
{
  "numeroPedido": "1020192",
  "ordenCompra": "P0001",
  "estado": "recibido",
  "fecha": "2026-11-24T10:30:00-06:00"
}
```

Si el proveedor asigna el número de pedido más tarde (procesamiento asíncrono), la respuesta puede venir con `numeroPedido` en `null`. En ese caso el endpoint 2.1 es obligatorio, y el proveedor debe indicar en cuánto tiempo, normalmente, queda asignado el número.

**Descripción gráfica:**

![Fase 2 - Descripción](Documentacion/fase2.png)

#### 2.1 - Consultar el pedido por nuestra orden de compra

Antes de colocar un pedido, Construplaza consulta si el proveedor ya lo tiene, para no comprar dos veces si una solicitud anterior se cortó. También lo usa para obtener el número de pedido cuando se asigna de forma asíncrona.

| Parámetro | Tipo | Descripción |
| :--- | :--- | :--- |
| `ordenCompra` | `string` | **Requerido**. Número de orden de compra de Construplaza |

**Ejemplo de respuesta:**

```json
{
  "ordenCompra": "P0001",
  "numeroPedido": "1020192",
  "estado": "procesado",
  "motivo": null,
  "lineas": [
    { "sku": "PRUEBA01", "cantidad": 2, "precio": 3239.00 }
  ]
}
```

- Si la orden no existe, debe responder `404` o una lista vacía, nunca un error `500`.
- Los valores posibles de `estado` deben estar documentados, por ejemplo `recibido`, `procesado`, `rechazado` y `anulado`. Si un pedido se rechaza o queda en revisión, `motivo` debe decir por qué.
- El proveedor debe indicar **cuál valor de `estado` significa que el pedido ya fue procesado** y tiene `numeroPedido`. Ese campo tiene que cambiar cuando el pedido se procesa: no sirven indicadores que se queden igual antes y después.

#### 2.2 - Obtener Factura

La facturación no es inmediata, por lo que Construplaza consulta periódicamente las facturas de cada pedido enviado. Con ellas compara lo facturado contra lo pedido y confirma la orden de compra.

| Parámetro | Tipo | Descripción |
| :--- | :--- | :--- |
| `pedido` | `string` | **Requerido**. Número de pedido del proveedor o número de orden de compra de Construplaza (el proveedor indica cuál) |

**Escenarios de facturación:**

| Escenario | Qué factura el proveedor | Qué hace Construplaza |
| :--- | :--- | :--- |
| 1. Factura completa | Todas las líneas y cantidades del pedido, sin excepción | Confirma la orden de compra tal como se envió |
| 2. Factura con menos | Una factura con menos líneas o menos cantidad que el pedido, y el resto no se va a facturar | Ajusta la orden de compra a lo facturado y la confirma |
| 3. Facturación parcial | Varias facturas en el tiempo, cada una con parte de las líneas o parte de la cantidad | Registra cada factura y deja pendiente lo que falta hasta que se facture |

Para distinguir el escenario 2 del 3, la respuesta debe traer `estado` con uno de estos valores:

- `pendiente`: el pedido todavía no tiene facturas.
- `parcial`: hay facturas y todavía falta facturar parte del pedido.
- `facturado`: el pedido ya no va a tener más facturas. Lo que no venga facturado no se entrega.

**Reglas:**
- Un pedido puede tener **varias facturas** si se entrega por partes. La respuesta debe traerlas todas.
- Las cantidades facturadas deben ser **múltiplo de `unidadesPorEmpaque`**, igual que al pedir. Si no lo son, Construplaza no puede confirmar la orden de forma automática.
- El número de factura debe ser el **consecutivo de la factura electrónica** (20 dígitos).
- Las cantidades deben venir en la misma `unidadVenta` de la Fase 1 y en el mismo SKU del pedido.
- Un pedido todavía sin facturar no es un error: responde con la lista de facturas vacía.

**Ejemplo de respuesta con factura disponible:**

```json
{
  "pedido": "1020192",
  "estado": "facturado",
  "facturas": [
    {
      "numero": "00100001010000088888",
      "fecha": "2026-11-25T09:00:00-06:00",
      "moneda": "CRC",
      "total": 7320.14,
      "lineas": [
        { "sku": "PRUEBA01", "cantidad": 2, "precioUnitario": 3239.00 }
      ]
    }
  ]
}
```

**Ejemplo de respuesta sin factura:**

```json
{
  "pedido": "1020192",
  "estado": "pendiente",
  "facturas": []
}
```

## Manejo de Errores

Construplaza decide si reintenta una solicitud según el código HTTP. Por eso la API debe respetar esta regla:

| Código HTTP | Significado | Qué hace Construplaza |
| :--- | :--- | :--- |
| `2xx` | Solicitud correcta | Continúa |
| `4xx` | Error en la solicitud (datos, artículo, cantidad) | No reintenta hasta corregir la orden |
| `401` / `403` | Credenciales inválidas o sin permiso | No reintenta hasta revisar las credenciales |
| `409` | La orden de compra ya existe | No reintenta; consulta el pedido con 2.1 |
| `5xx` | Falla temporal del proveedor | Reintenta más tarde |

Un error de datos o de credenciales nunca debe responder `5xx`, porque se reintentaría sin sentido. Un token inválido o vencido responde `401`.

**Formato de Respuesta en Caso de Error:**

```json
{
  "codigo": 23,
  "mensaje": "Stock disponible insuficiente para el SKU PRUEBA01.",
  "sku": "PRUEBA01"
}
```

**Catálogo de errores sugerido:**

| Código | Mensaje |
| :--- | :--- |
| `1` | No se envió un parámetro requerido. |
| `23` | Stock disponible insuficiente para el SKU. |
| `24` | La cantidad no es múltiplo del empaque del SKU. |
| `26` | Se solicitan demasiados productos. Debe indicar el máximo permitido. |
| `27` | El producto está desactivado. |
| `28` | Producto no autorizado o no existe. |
| `29` | Lista de productos vacía. |
| `30` | La orden de compra ya existe. |
| `31` | El pedido no tiene el formato correcto. |

Si el proveedor usa otros códigos, debe entregar su catálogo.

## Operación y cierres

Construplaza envía órdenes todos los días. Si el proveedor deja de procesar pedidos durante un periodo (vacaciones, inventario, mantenimiento o cambio de sistema), debe **avisar con anticipación las fechas de inicio y fin**. Así Construplaza puede pausar el envío o comprar a otro proveedor, en vez de dejar órdenes enviadas que nadie procesa.

## 🔧 Ambiente de Pruebas

El proveedor debe ofrecer un ambiente de pruebas con estas condiciones:

- **No genera pedidos ni facturas reales.**
- Tiene la **misma estructura de API** que producción, con credenciales propias.
- Tiene **SKUs de prueba con existencia y precio**, incluidos artículos por empaque y artículos sin existencia, y con sus **datos del producto completos** (imágenes y documentos incluidos), además de uno descontinuado con reemplazo.
- Permite **generar una factura de prueba** para un pedido de prueba, porque sin ella no se puede probar la confirmación.
- Se mantiene disponible hasta terminar todas las pruebas.

Si el ambiente de pruebas se elige con un parámetro o encabezado, por ejemplo `X-Environment: test`, debe estar documentado.

## Seguridad

- **Autenticación:** preferiblemente OAuth 2.0 (*client credentials*) o un token *Bearer*. Otros esquemas se pueden evaluar, pero deben estar documentados por completo.
- **Credenciales separadas** para pruebas y producción, entregadas por un canal seguro y nunca por correo en texto plano. El proveedor debe indicar cómo se rotan.
- **Lista blanca de IPs:** si el proveedor restringe el acceso por IP, Construplaza le entregará las IPs de origen al iniciar la integración.

## Lista de verificación para el proveedor

Antes de pasar a producción, el proveedor debe entregar:

- [ ] Documentación de los endpoints de la Fase 1, 1.1, la Fase 2, 2.1 y 2.2
- [ ] Credenciales de pruebas y de producción
- [ ] Lista de SKUs de prueba
- [ ] Unidad de venta y empaque de los artículos que maneja
- [ ] Especificaciones técnicas que reporta por tipo de artículo, con su nombre y unidad
- [ ] Si reporta existencias, y por cuál bodega
- [ ] Si el número de pedido es inmediato o asíncrono, y el tiempo esperado
- [ ] Catálogo de errores y valores de `estado`, indicando cuál significa pedido procesado
- [ ] Si factura completo, con menos o en parcialidades (escenarios de la 2.2)
- [ ] Calendario de cierres conocidos y cómo avisará los demás
- [ ] Límites de solicitudes, si existen
- [ ] Contacto técnico para incidentes

## Autor

Esto es una propuesta de trabajo desarrollada por CONSTRUPLAZA S.A

<img src="Documentacion/construplaza_logo.png" alt="Logo Construplaza" width="200"/>


## Bitácora de Documentación

- 2024-08-12 - Andrei Calderón Molina - Creación de la documentación necesaria para el proyecto de APIs

- 2024-08-16 - Andrei Calderón Molina - Revisión y ajuste de documentación

- 2024-10-11 - Andrei Calderón Molina - Agregación del endpoint necesario para la consulta de facturación

- 2024-11-05 - Andrei Calderón Molina - Agregación de ajuste de seguridad, lista blanca de ip

- 2026-11-24 - Andrei Calderón Molina - Corrección de ejemplos JSON, catálogo de errores, ortografía e índice

- 2026-11-24 - Erick Abarca - Actualización a la integración actual: se quita la Fase 3; se agregan unidad de venta, empaque y bodega en la Fase 1; consulta del pedido por orden de compra, estados y varias facturas por pedido en la Fase 2; regla de reintentos por código HTTP; requisitos del ambiente de pruebas y lista de verificación

- 2026-12-10 - Erick Abarca - Se agregan los datos del producto a la Fase 1 (1.1): descripción, códigos de barras, especificaciones técnicas, peso, medidas, cantidad por caja, imágenes, documentos, estado con reemplazo y fecha de actualización, a pedido de Andrei Calderón

- 2026-12-16 - Erick Abarca - Escenarios de facturación en la 2.2 (completa, con menos y parcial) con el `estado` del pedido, a pedido de Andrei Calderón; cantidades facturadas múltiplo del empaque; estado que indica pedido procesado en la 2.1; `401` para credenciales inválidas; aviso de cierres del proveedor
