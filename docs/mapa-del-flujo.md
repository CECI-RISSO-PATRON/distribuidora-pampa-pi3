# Mapa del flujo — Sistema original de Distribuidora Pampa

> Documento de diagnóstico (Paso 1). Describe el workflow **tal como lo dejó el freelance**, sin modificaciones.
> Fuente: lectura del archivo `workflows/original/distribuidora-pampa-original.json`.
> Pendiente: confirmar este mapa corriendo los pedidos de prueba en n8n.

---

## 1. Qué hace el sistema, en pocas palabras

Recibe un pedido de un comercio, revisa que el pedido y el comercio sean válidos, consulta si hay stock del producto, descuenta ese stock, registra el pedido como "confirmado" y después, al mismo tiempo: avisa por Slack al depósito y a ventas, pide el remito al proveedor de facturación, le pide a la IA que clasifique la prioridad del pedido según las observaciones del cliente, y anota la fecha del último pedido del comercio.

---

## 2. Datos generales del workflow

| Dato | Valor |
|---|---|
| Nombre en n8n | `Distribuidora Pampa - Gestion de Pedidos (ORIGINAL - NO TOCAR)` |
| Cantidad de nodos | 39 (18 del canal Web + 18 del canal Ventas + 3 notas adhesivas) |
| Canales de entrada | 2 (formulario web y casilla de ventas) |
| Servicios externos | Slack, OpenAI, proveedor de facturación |
| Dónde guarda los datos | n8n Data Tables (3 tablas) |

---

## 3. Qué entra

### Los dos canales

| Canal | Nodo de entrada | Dirección (path) del webhook |
|---|---|---|
| Formulario web | `Pedido Web` | `pampa-pedido-web` |
| Casilla de ventas (simulada) | `Pedido Casilla Ventas` | `pampa-pedido-ventas` |

Los dos son **webhooks**: direcciones de internet que quedan "escuchando" y se activan cuando alguien les manda un pedido.

### Qué trae cada pedido

| Campo | Ejemplo | Qué es |
|---|---|---|
| `pedido_id` | `PED-TEST-001` | Identificador único del pedido |
| `comercio_id` | `C-001` | Qué comercio hace el pedido |
| `producto` | `Lavandina Clasica 1L` | Qué producto pide (uno solo por pedido) |
| `cantidad` | `5` | Cuántas unidades |
| `observaciones` | `Cliente pide confirmar antes de las 18hs` | Texto libre que escribe el cliente |

### Las tablas que consulta y modifica

| Tabla | Qué guarda | Qué hace el flujo con ella |
|---|---|---|
| `pampa_comercios` | Los comercios clientes (nombre, zona, si está activo) | Lee si el comercio existe y está activo; actualiza la fecha del último pedido |
| `pampa_stock` | Los productos y cuántas unidades hay | Lee el stock y lo descuenta |
| `pampa_pedidos_trucho` | Los pedidos recibidos | Agrega el pedido nuevo y le anota la prioridad de la IA |

---

## 4. Recorrido paso a paso (canal Web)

El canal Ventas hace **exactamente lo mismo**, con los mismos pasos y el sufijo `(Ventas)` en el nombre.

### Parte A — En fila, un paso después del otro

| # | Nodo | Qué hace | Lo que hay que notar |
|---|---|---|---|
| 1 | `Pedido Web` | Recibe el pedido | Responde "OK" al formulario **apenas lo recibe**, antes de procesarlo. No pide ninguna clave para entrar. |
| 2 | `Normalizar Pedido (Web)` | Ordena los datos del pedido en 5 campos | — |
| 3 | `Validar Campos Obligatorios (Web)` | Revisa que haya `pedido_id`, `comercio_id` y `producto` | Si falta alguno, **el flujo termina sin avisar a nadie** (la salida "no" no está conectada). |
| 4 | `Validar Cantidad (Web)` | Revisa que la cantidad sea mayor a 0 | Igual que el anterior: si falla, termina en silencio. |
| 5 | `Buscar Comercio (Web)` | Busca el comercio en `pampa_comercios` | — |
| 6 | `Chequear Comercio Activo (Web)` | Revisa que el comercio esté activo | Si está inactivo, termina en silencio. |
| 7 | `Consultar Stock (Web)` | Busca el producto en `pampa_stock` | Si el producto no existe, la búsqueda no devuelve nada y el flujo se corta en silencio. |
| 8 | `Calcular Nuevo Stock (Web)` | Resta: stock actual − cantidad pedida | **No revisa si alcanza el stock.** Puede dar negativo. |
| 9 | `Descontar Stock (Web)` | Guarda el nuevo stock en la tabla | Descuenta **antes** de registrar y confirmar el pedido. |
| 10 | `Registrar Pedido (Web)` | Agrega el pedido a `pampa_pedidos_trucho` con estado "confirmado" | No revisa si ese `pedido_id` ya existía. El estado "confirmado" está escrito fijo. |

### Parte B — Desde acá se abre en 4 ramas al mismo tiempo

| Rama | Nodos | Qué hace | Lo que hay que notar |
|---|---|---|---|
| Avisos | `Armar Mensaje Deposito` → `Avisar Deposito` y `Avisar Ventas` | Manda a Slack (`#deposito-pampa` y `#ventas-pampa`) el mensaje "Nuevo pedido PED-… - producto xN para C-…" | El token de Slack está escrito dentro del nodo. |
| Remito | `Armar Payload Remito` → `Emitir Remito` | Pide el remito a `api.facturacion-pampa-demo.com` | La clave del proveedor está escrita dentro del nodo. Si falla, el stock ya se descontó. |
| IA | `Analizar Observaciones IA` → `Actualizar Prioridad Pedido` | Manda las observaciones a OpenAI (`gpt-4o-mini`) para que responda "alta", "media" o "baja", y guarda la respuesta en el pedido | La clave de OpenAI está escrita dentro del nodo. El texto del cliente llega directo al modelo, y lo que el modelo responda se guarda tal cual. |
| Comercio | `Actualizar Ultimo Pedido Comercio` | Anota en `pampa_comercios` la fecha y hora del pedido | — |

---

## 5. Qué sale

Cuando todo sale bien, el sistema produce:

1. Una fila nueva en `pampa_pedidos_trucho` con el pedido en estado "confirmado".
2. El stock del producto descontado en `pampa_stock`.
3. Dos mensajes en Slack: uno al depósito y uno a ventas.
4. Un remito emitido por el proveedor de facturación.
5. La prioridad del pedido (alta, media o baja) guardada en el pedido.
6. La fecha del último pedido actualizada en el comercio.

Cuando algo sale mal, **no sale nada**: ni alerta, ni registro, ni aviso al cliente.

---

## 6. Esquema simple

```
Pedido Web ──┐                                      (idéntico, duplicado)
             │                                      Pedido Casilla Ventas ──┐
             ▼                                                              ▼
     Normalizar → ¿Campos OK? → ¿Cantidad > 0? → ¿Comercio activo?
                       │no            │no               │no
                       ▼              ▼                 ▼
                   (se pierde)    (se pierde)       (se pierde)
             ▼ sí
     Consultar stock → Calcular nuevo stock → DESCONTAR STOCK → REGISTRAR PEDIDO
                                                                    │
                    ┌───────────────┬───────────────┬───────────────┤
                    ▼               ▼               ▼               ▼
              Slack depósito   Emitir remito    IA prioridad   Último pedido
              y ventas                          → guardar      del comercio
```

---

## 7. ¿Por qué hay dos canales con la lógica duplicada?

El sistema recibe pedidos por dos vías: el **formulario web** y la **casilla de mail de ventas** (en este ejercicio, la casilla está simulada con un segundo webhook). Lo más probable es que el freelance haya construido primero el canal web y después, para sumar la casilla, **copió y pegó** los 18 nodos y les cambió el nombre.

Los dos canales hacen exactamente lo mismo; lo único que cambia es por dónde entra el pedido. Esa duplicación trae problemas:

- **Cada arreglo hay que hacerlo dos veces.** Si se corrige algo en un canal y se olvida el otro, los dos empiezan a comportarse distinto.
- **El workflow es el doble de grande** y más difícil de leer.
- **Las claves están repetidas:** cada credencial aparece en los dos canales.

La forma correcta (que se resuelve en el refactor) es que los dos canales entren a un **único flujo común**, y que la lógica exista una sola vez.

---

## 8. Lo que llama la atención (insumo para el inventario de fallas)

Resumen de lo marcado arriba. Cada punto se analiza y se prioriza en `inventario-fallas.md`:

- Claves de Slack, OpenAI y facturación escritas dentro de los nodos.
- El stock se descuenta antes de confirmar el pedido, y nada lo devuelve si algo falla después.
- No se controla si el pedido ya existe: un reenvío genera un duplicado y descuenta stock dos veces.
- No se controla si hay stock suficiente: el stock puede quedar negativo.
- Los pedidos inválidos, de comercios inactivos o de productos inexistentes se pierden sin aviso.
- El webhook responde "OK" antes de procesar, y no pide autenticación.
- El texto del cliente llega directo a la IA, y su respuesta se guarda sin validar.
- No hay reintentos, ni manejo de errores, ni registro de lo que pasa en cada corrida.
- La lógica de los dos canales está duplicada.
