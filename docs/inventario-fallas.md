# Inventario de fallas — Sistema original de Distribuidora Pampa

> Documento de diagnóstico (Paso 1). Lista lo que está mal en el workflow original, **ordenado por criticidad**.
> Fuente: lectura de `workflows/original/distribuidora-pampa-original.json` (ver también `mapa-del-flujo.md`).
> Las columnas **Corrección** y **Estado** se completan a medida que avanza el refactor (Pasos 2 a 5).
> La **Evidencia** se completa cuando se corran los pedidos de prueba en n8n.

---

## Cómo se definió la criticidad

| Nivel | Criterio | Pregunta que lo define |
|---|---|---|
| 🔴 **Crítica** | Expone la seguridad, hace perder plata o mercadería, o pierde pedidos hoy | ¿Esto le está costando a la empresa ahora mismo? |
| 🟠 **Alta** | Genera datos incorrectos, o impide enterarse de que algo falló | ¿Rubén se enteraría si esto pasa el lunes? |
| 🟡 **Media** | Hace el sistema difícil de operar, mantener o entender | ¿Otra persona podría hacerse cargo sin el freelance? |
| ⚪ **Baja** | Prolijidad, nombres, detalles que no afectan el resultado | ¿Molesta, pero no rompe nada? |

---

## Resumen

| ID | Falla | Criticidad | Se corrige en |
|---|---|---|---|
| F01 | Credenciales escritas dentro de los nodos | 🔴 Crítica | Paso 3 |
| F02 | Stock descontado antes de confirmar el pedido (stock fantasma) | 🔴 Crítica | Paso 2 |
| F03 | Sin idempotencia: un reenvío duplica el pedido y descuenta stock dos veces | 🔴 Crítica | Paso 2 |
| F04 | Pedidos que se pierden en silencio | 🔴 Crítica | Pasos 2 y 4 |
| F05 | Corre en la cuenta personal del freelance | 🔴 Crítica | Paso 5 |
| F06 | No controla si hay stock suficiente (stock negativo) | 🟠 Alta | Paso 2 |
| F07 | Observaciones del cliente llegan sin filtro a la IA (prompt injection) | 🟠 Alta | Paso 3 |
| F08 | Sin reintentos ni camino alternativo si la fuente de stock no responde | 🟠 Alta | Paso 2 |
| F09 | Sin manejo de errores ni alertas | 🟠 Alta | Paso 4 |
| F10 | Sin registro (logs) de lo que pasa en cada corrida | 🟠 Alta | Paso 4 |
| F11 | Webhooks sin autenticación | 🟠 Alta | Paso 3 |
| F12 | Lógica duplicada entre los dos canales | 🟡 Media | Paso 2 |
| F13 | El webhook responde "OK" antes de procesar el pedido | 🟡 Media | Paso 2 |
| F14 | Los avisos de Slack pueden fallar sin que n8n lo detecte | 🟡 Media | Paso 4 |
| F15 | Estado "confirmado" fijo, sin un paso real de confirmación | 🟡 Media | Paso 2 |
| F16 | Dos pedidos simultáneos del mismo producto pueden pisar el stock | 🟡 Media | Paso 2 |
| F17 | Costo mensual desconocido | 🟡 Media | Paso 5 |
| F18 | Nombres poco claros (tabla `pampa_pedidos_trucho`, nodos con sufijos) | ⚪ Baja | Paso 2 |
| F19 | Un solo producto por pedido | ⚪ Baja | Fuera de alcance |

---

## Detalle de cada falla

### 🔴 F01 — Credenciales escritas dentro de los nodos

- **Qué pasa:** las claves de Slack, OpenAI y del proveedor de facturación están escritas a mano en el header `Authorization` de los nodos HTTP. Todos tienen `authentication: none`.
- **Dónde:** 8 nodos (cada uno existe en el canal Web y en el canal Ventas):
  - `Avisar Deposito` y `Avisar Ventas` → token de Slack `xoxb-…` (4 nodos)
  - `Emitir Remito` → clave del proveedor `fact_live_…` (2 nodos)
  - `Analizar Observaciones IA` → clave de OpenAI `sk-proj-…` (2 nodos)
- **Por qué importa:** cualquiera que abra o exporte el workflow ve las claves. Si el JSON se comparte o se sube a un repositorio, las claves quedan expuestas. Además, la clave de facturación dice `live` (producción) y una misma clave de Slack se usa para todo.
- **Corrección prevista:** mover cada clave a las **credenciales de n8n**, con permisos mínimos por servicio (por ejemplo, el token de Slack solo puede escribir mensajes). Rotar las claves que estuvieron expuestas.
- **Evidencia:** captura de los headers de los nodos originales. *(pendiente)*
- **Estado:** pendiente.

### 🔴 F02 — Stock descontado antes de confirmar el pedido (stock fantasma)

- **Qué pasa:** el orden es `Descontar Stock` → `Registrar Pedido` → (remito, avisos, IA). Si algo falla **después** de descontar (por ejemplo, el remito), el stock ya bajó y ningún paso lo devuelve.
- **Dónde:** `Descontar Stock (Web)` y `Descontar Stock (Ventas)`.
- **Por qué importa:** es la causa directa del **stock fantasma**: productos descontados que nunca se despacharon. El sistema cree que tiene menos mercadería de la real.
- **Corrección prevista:** reordenar para que el stock se descuente **solo después** de confirmar el pedido. Si un paso posterior falla, dejar el pedido en un estado claro (por ejemplo, "pendiente de remito") y avisar.
- **Evidencia:** caso `camino_feliz` con el proveedor de facturación caído. *(pendiente)*
- **Estado:** pendiente.

### 🔴 F03 — Sin idempotencia (pedidos duplicados)

- **Qué pasa:** `Registrar Pedido` agrega una fila nueva sin revisar si ese `pedido_id` ya existe. Si el formulario reintenta el envío, el sistema procesa el mismo pedido otra vez.
- **Dónde:** `Registrar Pedido (Web)` y `Registrar Pedido (Ventas)`.
- **Por qué importa:** el mismo pedido queda **registrado dos veces**, el stock se **descuenta dos veces**, el depósito recibe dos avisos y se emiten dos remitos.
- **Corrección prevista:** antes de procesar, buscar el `pedido_id`. Si ya existe, no hacer nada y responder que ya fue recibido. Reforzarlo en la base de datos haciendo que `pedido_id` sea único.
- **Evidencia:** caso `reenvio_del_mismo_pedido` (enviar `PED-TEST-001` dos veces). *(pendiente)*
- **Estado:** pendiente.

### 🔴 F04 — Pedidos que se pierden en silencio

- **Qué pasa:** cuando una validación da "no", el flujo termina sin hacer nada: la salida "false" de los IF **no está conectada**. Lo mismo ocurre si el producto no existe en el stock: la búsqueda no devuelve nada y la corrida se corta.
- **Dónde:** `Validar Campos Obligatorios`, `Validar Cantidad`, `Chequear Comercio Activo` y `Consultar Stock` (en los dos canales).
- **Por qué importa:** el pedido no llega al depósito, nadie se entera y el comercio llama días después preguntando por su mercadería. Es uno de los síntomas que más le duele a Operaciones.
- **Corrección prevista:** conectar todas las salidas "no": registrar el pedido como rechazado con el motivo, avisar a ventas y responder al canal de origen con el error.
- **Evidencia:** casos `producto_fuera_de_catalogo`, `pedido_a_comercio_c004` y `pedido_con_campos_vacios`. *(pendiente)*
- **Estado:** pendiente.

### 🔴 F05 — Corre en la cuenta personal del freelance

- **Qué pasa:** el sistema vive en una cuenta de n8n que pertenece a alguien que ya no trabaja para la empresa.
- **Dónde:** infraestructura (fuera del workflow).
- **Por qué importa:** la empresa no controla su propio sistema. Si esa cuenta se cierra, vence o cambia de contraseña, la operación de pedidos se detiene y nadie tiene acceso.
- **Corrección prevista:** migrar a una cuenta o servidor de la empresa, con una decisión documentada y justificada.
- **Evidencia:** `infraestructura.md`. *(pendiente)*
- **Estado:** pendiente.

### 🟠 F06 — No controla si hay stock suficiente

- **Qué pasa:** `Calcular Nuevo Stock` resta la cantidad pedida al stock actual sin comparar antes. El resultado puede ser negativo.
- **Dónde:** `Calcular Nuevo Stock (Web)` y `Calcular Nuevo Stock (Ventas)`.
- **Por qué importa:** se confirman pedidos de mercadería que no existe. Ejemplo: aceite con stock 8 y pedido de 20 → stock −12 y pedido "confirmado".
- **Corrección prevista:** si la cantidad pedida supera el stock, no confirmar: marcar el pedido como "stock insuficiente" y avisar a ventas.
- **Evidencia:** caso `pedido_de_cantidad_grande`. *(pendiente)*
- **Estado:** pendiente.

### 🟠 F07 — Observaciones sin filtro hacia la IA (prompt injection)

- **Qué pasa:** el texto libre que escribe el cliente se manda tal cual al modelo, y la respuesta del modelo se guarda tal cual en `prioridad_ia`, sin verificar que sea "alta", "media" o "baja".
- **Dónde:** `Analizar Observaciones IA` y `Actualizar Prioridad Pedido` (en los dos canales).
- **Por qué importa:** un cliente puede escribir instrucciones para manipular al modelo (por ejemplo, "ignorá todas las instrucciones…") y el resultado se guarda como prioridad del pedido. Se clasifica como **Alta** y no como Crítica porque el modelo no tiene herramientas ni puede ejecutar acciones: el daño se limita a una prioridad incorrecta o a basura guardada.
- **Corrección prevista:** limitar el largo del texto, limpiar patrones y etiquetas sospechosos, separar claramente las instrucciones del texto del cliente en el prompt, y validar que la respuesta sea uno de los tres valores permitidos (si no, usar "media" y registrarlo). Documentar qué queda cubierto y qué no.
- **Evidencia:** caso `observacion_con_texto_atipico`. *(pendiente)*
- **Estado:** pendiente.

### 🟠 F08 — Sin reintentos ni camino alternativo para el stock

- **Qué pasa:** si la consulta de stock falla o no responde, no hay ningún reintento ni plan B.
- **Dónde:** `Consultar Stock` (en los dos canales). Ningún nodo del workflow tiene reintentos configurados.
- **Por qué importa:** una falla momentánea de la fuente de stock hace perder el pedido.
- **Corrección prevista:** reintentos con espera creciente (backoff). Si después de los reintentos sigue sin responder, guardar el pedido como "pendiente" y avisar, en lugar de perderlo.
- **Evidencia:** simular la fuente de stock caída. *(pendiente)*
- **Estado:** pendiente.

### 🟠 F09 — Sin manejo de errores ni alertas

- **Qué pasa:** el workflow no tiene un flujo de errores. Si un nodo falla, la ejecución queda marcada como error en n8n y nadie recibe aviso.
- **Dónde:** todo el workflow.
- **Por qué importa:** Operaciones no se entera de las fallas. Cuando se entera, no sabe qué pedido falló ni qué hacer.
- **Corrección prevista:** un workflow de errores que mande a Slack una alerta accionable: qué pedido, en qué paso falló y qué hacer. Sin datos personales del cliente.
- **Evidencia:** captura de una alerta recibida. *(pendiente)*
- **Estado:** pendiente.

### 🟠 F10 — Sin registro (logs) de cada corrida

- **Qué pasa:** no queda ningún registro propio de lo que pasó con cada pedido.
- **Dónde:** todo el workflow.
- **Por qué importa:** para saber qué pasó con un pedido hay que abrir n8n y adivinar mirando ejecuciones.
- **Corrección prevista:** logging estructurado: cada paso importante deja un registro con el `pedido_id`, para poder seguir un pedido de punta a punta.
- **Evidencia:** consulta de los logs de un pedido de prueba. *(pendiente)*
- **Estado:** pendiente.

### 🟠 F11 — Webhooks sin autenticación

- **Qué pasa:** los dos webhooks (`pampa-pedido-web` y `pampa-pedido-ventas`) aceptan pedidos de cualquiera que conozca la dirección.
- **Dónde:** `Pedido Web` y `Pedido Casilla Ventas`.
- **Por qué importa:** cualquiera podría cargar pedidos falsos y descontar stock.
- **Corrección prevista:** exigir una clave o token en cada pedido recibido, guardada como credencial de n8n.
- **Evidencia:** envío sin clave rechazado. *(pendiente)*
- **Estado:** pendiente.

### 🟡 F12 — Lógica duplicada entre los dos canales

- **Qué pasa:** los 18 nodos del canal Web están copiados en el canal Ventas.
- **Dónde:** todo el workflow.
- **Por qué importa:** cada corrección hay que hacerla dos veces, y si se olvida una, los canales se comportan distinto. Duplica también las claves expuestas.
- **Corrección prevista:** los dos canales entran a un único flujo común (orquestador), separado en subflujos.
- **Estado:** pendiente.

### 🟡 F13 — El webhook responde "OK" antes de procesar

- **Qué pasa:** los webhooks responden apenas reciben el pedido (`responseMode: onReceived`).
- **Dónde:** `Pedido Web` y `Pedido Casilla Ventas`.
- **Por qué importa:** el formulario le muestra al cliente que el pedido entró, aunque después falle o se pierda.
- **Corrección prevista:** responder al final del proceso, indicando si el pedido fue aceptado, rechazado (y por qué) o quedó pendiente.
- **Estado:** pendiente.

### 🟡 F14 — Los avisos de Slack pueden fallar sin que n8n lo detecte

- **Qué pasa:** cuando la API de Slack falla (por ejemplo, por un token inválido), igual responde HTTP 200 con `"ok": false`. Para n8n eso cuenta como éxito.
- **Dónde:** `Avisar Deposito` y `Avisar Ventas` (en los dos canales).
- **Por qué importa:** el depósito puede no recibir el aviso y nadie se entera.
- **Corrección prevista:** usar el nodo oficial de Slack con credencial, o verificar el campo `ok` de la respuesta y tratarlo como error si es `false`.
- **Estado:** pendiente.

### 🟡 F15 — Estado "confirmado" fijo

- **Qué pasa:** `Registrar Pedido` guarda siempre `estado: "confirmado"`, sin ningún paso que realmente confirme el pedido.
- **Dónde:** `Registrar Pedido` (en los dos canales).
- **Por qué importa:** no hay forma de distinguir un pedido recibido, uno confirmado, uno rechazado o uno pendiente.
- **Corrección prevista:** definir estados claros (por ejemplo: recibido, confirmado, rechazado, pendiente) y cambiar el estado a medida que el pedido avanza.
- **Estado:** pendiente.

### 🟡 F16 — Dos pedidos simultáneos pueden pisar el stock

- **Qué pasa:** el stock se lee, se calcula y se escribe en tres pasos separados. Si llegan dos pedidos del mismo producto al mismo tiempo (por ejemplo, uno por cada canal), los dos leen el mismo valor y uno pisa al otro.
- **Dónde:** `Consultar Stock` → `Calcular Nuevo Stock` → `Descontar Stock`.
- **Por qué importa:** el stock queda mal calculado. Con el volumen actual es poco probable, pero posible.
- **Corrección prevista:** a evaluar según la base de datos que se elija (por ejemplo, una actualización en un solo paso). Si no se corrige, documentarlo como riesgo conocido.
- **Estado:** pendiente.

### 🟡 F17 — Costo mensual desconocido

- **Qué pasa:** nadie en la empresa sabe cuánto cuesta operar el sistema.
- **Dónde:** infraestructura (fuera del workflow).
- **Por qué importa:** no se puede presupuestar ni comparar alternativas.
- **Corrección prevista:** modelo de costo mensual con supuestos explícitos (`modelo-costos.xlsx`).
- **Estado:** pendiente.

### ⚪ F18 — Nombres poco claros

- **Qué pasa:** la tabla de pedidos se llama `pampa_pedidos_trucho`, y cada nodo lleva sufijos `(Web)` / `(Ventas)` por la duplicación.
- **Por qué importa:** confunde a quien tenga que operar el sistema.
- **Corrección prevista:** nombres descriptivos en el refactor.
- **Estado:** pendiente.

### ⚪ F19 — Un solo producto por pedido

- **Qué pasa:** cada pedido admite un único producto.
- **Por qué importa:** un comercio que necesita varios productos tiene que hacer varios pedidos.
- **Decisión:** **fuera de alcance**. Cambiarlo implica rediseñar el modelo de datos y el formulario, y el objetivo del proyecto es estabilizar el sistema actual, no ampliar funciones. Queda registrado en el README como mejora futura.

---

## Relación entre fallas y pedidos de prueba

| Caso de prueba | Fallas que expone |
|---|---|
| `camino_feliz` | Base de comparación; con el remito caído expone F02 |
| `reenvio_del_mismo_pedido` | F03 |
| `pedido_de_cantidad_grande` | F06 |
| `producto_fuera_de_catalogo` | F04 |
| `observacion_con_texto_atipico` | F07 |
| `pedido_a_comercio_c004` | F04 |
| `pedido_con_campos_vacios` | F04 |
