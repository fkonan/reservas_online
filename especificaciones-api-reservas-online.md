# API de reservas online — referencia completa

Contrato entre el backend **appsos** (Laravel, `c:\laragon\www\appsos`) y el landing **reservas_online** (Angular 20, `C:\projects\reservas_online`). Este archivo existe con el mismo contenido en la raíz de los dos repositorios: si cambia la API o la forma de consumirla, se actualiza en ambos.

**Verificado contra el código el 2026-12-29** (appsos rama `last`, reservas_online rama `fhernandez`) y con pruebas de solo lectura contra el backend local. Describe lo que el código **hace hoy**, no lo que debería hacer: las diferencias con lo esperado están en la [sección 9](#9-diferencias-conocidas-y-pendientes).

Este documento es el índice y la referencia de todos los endpoints. El detalle de algunos temas sigue en los documentos por funcionalidad ([sección 11](#11-documentos-relacionados)); donde esos documentos contradigan a este, vale este.

---

## 1. Mapa de endpoints

| # | Método y ruta | Autenticación | Lo consume el landing | Backend |
|---|---|---|---|---|
| 1 | `GET /ciudades` | ninguna (ruta web) | `ciudades.service.ts` | closure en `routes/web.php` |
| 2 | `GET /sedes/{ciudad_id}` | ninguna (ruta web) | `sedes.service.ts` | `SedesController@getSede` |
| 3 | `GET /api/sedes/{ciudad_id}` | HMAC | no (usa la #2) | `SedesController@getSede` |
| 4 | `GET /api/tipo-servicio` | HMAC | no | `TipoServicioController@cargarDatos` |
| 5 | `GET /api/categorias-por-sede/{sede_id}` | HMAC | `servicios.service.ts` | `ServiciosController@getCategoriasSede` |
| 6 | `POST /api/servicios-por-categoria` | HMAC | no | `ServiciosController@getServiciosCategoria` |
| 7 | `GET /api/servicio-web/{id}` | HMAC | `servicio-web.service.ts` | `ServiciosController@getServicioById` |
| 8 | `GET /api/promociones-vigentes` | HMAC | `promociones.service.ts` | `PromocionController@getPromocionesVigentes` |
| 9 | `POST /api/agenda-web` | HMAC | `servicios.service.ts` | `AgendaController@getAgendaWeb` |
| 10 | `GET /api/cliente/{documento}` | HMAC | `clientes.service.ts` | `ClientesController@clienteByDocumento` |
| 11 | `POST /api/payment/generate-link` | HMAC | `agenda.service.ts` | `PaymentController@generateLink` |
| 12 | `GET /api/payment/validate/{link}` | HMAC | `validar-pago.service.ts` (polling) | `PaymentController@paymentValidate` |
| 13 | `GET /api/payment/abandon/{link}?token=` | `APP_TOKEN` en query | `validar-pago.component.ts` (`sendBeacon`) | `PaymentController@abandonTransaction` |
| 14 | `GET /api/payment/debug-expire/{link}?token=` | `APP_TOKEN` en query | no (diagnóstico manual) | `PaymentController@debugExpire` |
| 15 | `POST /api/webhook-bold` | firma de Bold | no (lo llama Bold) | `PaymentController@webhookBold` |
| 16 | `POST /api/frontend-logs` | ninguna (throttle) | `logging.service.ts` (`fetch`) | `FrontendLogController@store` |

Rutas del backend en `routes/api.php` (las `/api/...`) y al final de `routes/web.php` (`/ciudades`, `/sedes/{id}`). Los servicios del landing están en `src/app/shared/services/`.

---

## 2. Convenciones generales

### 2.1 URL base

El landing arma todas las URL con `environment.baseUrl` (`src/app/environments/env.dev.ts`), que **termina en `/`** y no incluye `api`:

- `{baseUrl}api/...` para la API.
- `{baseUrl}ciudades` y `{baseUrl}sedes/{id}` para las dos rutas web.
- `{baseUrl}storage/...` para imágenes.

Solo existe `env.dev.ts`: no hay archivo de entorno por ambiente, se cambia la línea de `baseUrl` a mano (producción `https://sos.fhernandez-dev.com/`, local `http://appsos.test/`).

### 2.2 Autenticación HMAC (`X-APP-TOKEN`)

Middleware `validar_token` (`app/Http/Middleware/validarToken.php`). Cada petición lleva:

```
X-APP-TOKEN: hex( HMAC-SHA256( MÉTODO + path + body , APP_TOKEN ) )
```

- `MÉTODO` en mayúsculas (`GET`, `POST`).
- `path` es la ruta **con** `/api` y **sin** dominio ni query string. Ejemplo: `/api/categorias-por-sede/3`. El query string no entra en la firma.
- `body` es el texto exacto que viaja en la petición. En `GET` es cadena vacía. En `POST` el landing firma `JSON.stringify(req.body)`, que es lo mismo que envía `HttpClient`; si otro cliente reordena claves o agrega espacios, la firma no coincide.
- `APP_TOKEN` es el mismo valor en el `.env` de Laravel y en `environment.APP_TOKEN` del landing.

Si falta o no coincide: **HTTP 400** `{"error":"No autorizado"}`.

En el landing lo agrega el interceptor `ValidarToken` (`src/app/shared/interceptors/validar-token.interceptor.ts`) a todas las peticiones de `HttpClient`, salvo las URL que contienen `{baseUrl}ciudades`, `{baseUrl}sedes` o `api/payment/abandon/`.

Ejemplo para probar a mano (bash):

```bash
TOKEN='<APP_TOKEN>'
RUTA='/api/categorias-por-sede/3'
FIRMA=$(printf '%s' "GET${RUTA}" | openssl dgst -sha256 -hmac "$TOKEN" | sed 's/^.*= //')
curl -H "Accept: application/json" -H "X-APP-TOKEN: $FIRMA" "http://appsos.test${RUTA}"

# POST: el cuerpo firmado debe ser idéntico al enviado
BODY='{"sede_id":3,"tipo_servicio_id":3,"fecha":"2026-12-30"}'
FIRMA=$(printf '%s' "POST/api/agenda-web${BODY}" | openssl dgst -sha256 -hmac "$TOKEN" | sed 's/^.*= //')
curl -H "Accept: application/json" -H "Content-Type: application/json" \
     -H "X-APP-TOKEN: $FIRMA" -d "$BODY" http://appsos.test/api/agenda-web
```

### 2.3 Límite de peticiones y CORS

- Todas las rutas `/api/*` pasan por `throttle:api`: **60 peticiones por minuto por IP** (cabeceras `X-RateLimit-Limit` / `X-RateLimit-Remaining`; al superarlo, HTTP 429). Clientes detrás de una misma IP comparten el cupo. El polling de validación gasta 12 por minuto.
- `POST /api/frontend-logs` tiene además `throttle:10,1` (10 por minuto).
- Las rutas web `/ciudades` y `/sedes/{id}` no tienen límite.
- CORS (`config/cors.php`): se aceptan todos los orígenes, métodos y cabeceras.

### 2.4 Formas de las respuestas de error

No hay un formato único. Según el punto donde falla:

| Origen | HTTP | Cuerpo |
|---|---|---|
| Firma HMAC inválida | 400 | `{"error":"No autorizado"}` |
| `$request->validate()` (agenda-web, servicios-por-categoria, frontend-logs) | 422 | `{"message":"...", "errors":{"campo":["..."]}}` |
| `Validator::make` en generate-link | 422 | `{"success":false, "message":"primer error", "errors":["texto", "texto"]}` |
| Validación de `/api/cliente/{documento}` | 422 | `{"success":false, "message":"...", "errors":{"documento":["..."]}}` |
| Regla de negocio (pagos) | 422 | `{"success":false, "message":"...", "errors":[]}` o con `"data":[]` |
| Excepción atrapada (pagos) | 500 | `{"success":false, "errors":["mensaje de la excepción"]}` |
| Error de base de datos atrapado (pagos) | **200** | `{"success":false, "errors":["Se ha producido un error N en la base de datos"], "errorMessage":"..."}` |
| Ruta inexistente, límite superado, error no atrapado | 404 / 429 / 500 | formato por defecto de Laravel: `{"message":"..."}` |

Las validaciones con `$request->validate()` solo responden 422 en JSON si la petición trae `Accept: application/json` (Angular `HttpClient` lo envía; un `fetch` sin esa cabecera recibe un 302).

### 2.5 Formatos de datos

- **Hora de agenda**: texto de `agenda.hora` (`varchar(10)`), con el formato de `config/global.php`: `"6:30am"`, `"9:30am"`, `"12:30pm"`, `"2:00pm"`. No es `HH:mm:ss`. Se envía de vuelta tal como se recibió.
- **Fechas**: enviar `YYYY-MM-DD`. El backend acepta cualquier fecha que entienda Carbon; ver la nota de zona horaria en el [punto 14 de la sección 9](#9-diferencias-conocidas-y-pendientes).
- **Dinero**: pesos colombianos sin decimales. `valor_abono` llega como entero; `precio_promocion` (`decimal(10,2)`) llega como texto, por ejemplo `"150000.00"`.
- **Marcas de tiempo** (`created_at`, `updated_at`): ISO 8601 en UTC, por ejemplo `"2025-02-03T04:02:17.000000Z"`.
- **Imágenes**: llegan de tres formas y el landing las resuelve así:
  - `sedes[].foto`: ruta relativa al disco público (`sedes/fotos/NOMBRE.PNG`) → `{baseUrl}storage/{foto}`.
  - `servicios[].imagen`, `promociones[].imagen_url`: URL absoluta, se usa tal cual.
  - `web.imagen_portada` e imágenes dentro de `contenido_json`: pueden ser absolutas o relativas (`/storage/...`); `getImageUrl()` antepone `baseUrl` solo si no empiezan por `http`.

---

## 3. Flujo de reserva

Rutas del landing con `HashLocationStrategy` (todas bajo `/#/`).

```
/#/                 GET /ciudades · GET /sedes/{ciudad_id}
/#/categorias       GET /api/categorias-por-sede/{sede_id}
/#/promociones      GET /api/promociones-vigentes          → navega a /#/servicios/{servicio_id}
/#/servicios/{id}   GET /api/servicio-web/{id}
/#/horario          POST /api/agenda-web   (al elegir día)  → modal con web.aviso_final
/#/detalle-pago     GET /api/cliente/{documento}
                    POST /api/payment/generate-link         → aparta el cupo 10 minutos y devuelve la URL de Bold
                    abre Bold en pestaña nueva (o en la misma si el navegador no deja)
/#/validar-pago?bold-order-id=LNK_xxx
                    GET /api/payment/validate/LNK_xxx       cada 5 s, máximo 24 veces (2 minutos)

En paralelo, del lado del servidor:
  Bold → POST /api/webhook-bold (SALE_APPROVED)             → ejecuta la misma validación del pago
  Bold → redirige el navegador a CALLBACK_URL               → debe terminar en /#/validar-pago?bold-order-id=LNK_xxx
  cron cada minuto → job ValidarTransaction                 → confirma o expira lo que siga ACTIVE/PROCESSING
```

Datos que el landing guarda entre pantallas (`localStorage`): `ciudadSeleccionada`, `servicio`, `valorAbono`, `aviso_final`, `servicio_reservado`, `fe_log_queue`. La sede por defecto es `DEFAULT_SEDE_ID = 3` (`servicios.service.ts`); el backend también crea los cupos de agenda con `sede_id = 3` (`AgendaController@store`).

---

## 4. Catálogo

### 4.1 `GET /ciudades`

Sin autenticación. Devuelve un arreglo plano (sin envoltorio `success`/`data`).

```json
[ { "id": 1, "ciudad": "BUCARAMANGA" } ]
```

### 4.2 `GET /sedes/{ciudad_id}` y `GET /api/sedes/{ciudad_id}`

Mismo controlador; la primera es ruta web sin autenticación (la que usa el landing) y la segunda exige HMAC. **El parámetro es el id de la ciudad**, no el de la sede. Devuelve un arreglo plano con todas las sedes de esa ciudad (no filtra por `estado`); arreglo vacío si no hay.

```json
[
  {
    "id": 3,
    "ciudad_id": 1,
    "nombre_sede": "SOS BUCARAMANGA",
    "documento_responsable": "1000000000",
    "nombre_responsable": "NOMBRE RESPONSABLE",
    "direccion": "CR 00 00 00 LC 1",
    "telefono": "3000000000",
    "horario_atencion": "8:30 AM A 6:00 PM",
    "correo_sede": "sede@ejemplo.com",
    "whatsapp": "3000000000",
    "foto": "sedes/fotos/SOS BUCARAMANGA.PNG",
    "estado": 1,
    "created_at": "2025-02-03T04:02:17.000000Z",
    "updated_at": "2025-02-03T04:02:55.000000Z",
    "ciudad_nombre": "BUCARAMANGA"
  }
]
```

### 4.3 `GET /api/tipo-servicio`

No lo consume el landing. Arreglo plano ordenado por `id` descendente.

```json
[ { "id": 4, "tipo_servicio": "Recuperacion", "valor_abono": 50000 },
  { "id": 3, "tipo_servicio": "Alisado", "valor_abono": 50000 } ]
```

### 4.4 `GET /api/categorias-por-sede/{sede_id}`

Categorías con sus servicios para una sede. Solo entran servicios asociados a la sede (`servicio_sede`) que tengan `servicio_web.published = 1`; las categorías sin servicios no aparecen. Un `sede_id` inexistente devuelve `data: []` (no se valida).

Orden garantizado por el servidor (el landing no reordena): categorías por `orden` y luego nombre; servicios por `servicio_web.orden` (sin orden van al final) y luego `nombre_comercial`.

```json
{
  "success": true,
  "total_categorias": 2,
  "data": [
    {
      "id": 1,
      "categoria": "SISTEMAS DE ALISADO / ANTI-FRIZZ",
      "orden": 1,
      "servicios": [
        {
          "id": 2,
          "nombre_comercial": "Sistema Liso HD",
          "slug": "sistema-liso-hd",
          "orden": 3,
          "descripcion": null,
          "duracion": null,
          "recomendaciones": null,
          "iconos": "<span class=\"material-symbols-outlined\">dermatology</span>",
          "obsequio": null,
          "imagen": "https://dominio/storage/imagenes/uuid.png",
          "tipo_servicio": { "id": 3, "tipo_servicio": "Alisado", "valor_abono": 50000 }
        }
      ]
    }
  ]
}
```

`iconos` es HTML. `tipo_servicio` puede ser `null`. Más detalle en `especificaciones-api-categorias-por-sede.md`.

### 4.5 `POST /api/servicios-por-categoria`

No lo consume el landing actualmente (el detalle se pide por id con 4.6).

Body: `sede_id` y `categoria_id`, enteros obligatorios que deben existir (si no, 422).

Devuelve los servicios de la categoría en esa sede con `estado = 1` y `published = 1`, cada uno con la misma estructura de 4.6 más `sede_id`, y **sin** `web.duracion`:

```json
{ "success": true, "sede_id": 3, "categoria_id": 1, "total": 2, "data": [ { "...": "ver 4.6" } ] }
```

### 4.6 `GET /api/servicio-web/{id}`

Detalle público de un servicio. `{id}` debe ser numérico (si no, 404 de ruta). Si el servicio no existe, tiene `estado = 0` o no está publicado: **404** `{"success":false,"message":"Servicio no encontrado o no disponible."}`.

```json
{
  "success": true,
  "data": {
    "id": 2,
    "servicio": "liso HD",
    "nombre_comercial": "Sistema Liso HD",
    "duracion": null,
    "tipo_servicio_id": 3,
    "categoria_id": 1,
    "web": {
      "id": 2,
      "slug": "sistema-liso-hd",
      "titulo_publico": "Sistema Liso HD",
      "subtitulo": null,
      "descripcion_corta": null,
      "imagen_portada": "https://dominio/storage/imagenes/servicios-web/uuid.png",
      "texto_boton_agenda": "AGENDA AQUI",
      "mostrar_agenda": true,
      "published": true,
      "duracion": "6h",
      "aviso_final": {
        "titulo": "Antes de continuar lee con atención",
        "parrafos": ["Texto 1", "Texto 2"],
        "texto_aceptacion": null
      },
      "secciones": [
        {
          "id": 8,
          "tipo_seccion": "descripcion",
          "titulo": null,
          "subtitulo": null,
          "contenido_json": { "parrafos": ["..."] },
          "orden": 1,
          "usa_acordeon": false
        }
      ]
    },
    "atributos": [
      { "id": 1, "nombre": "Sin formol", "slug": "sin-formol", "icono": "eco", "descripcion": null }
    ]
  }
}
```

- `secciones` trae solo las visibles, ordenadas por `orden`.
- `tipo_seccion` es uno de: `descripcion`, `recomendaciones`, `beneficios`, `promocion`, `garantia`, `diagnostico`, `tribu_vip`, `consideraciones_tecnicas`, `obsequios`, `texto_libre`, `faq`, `cta_secundario`, `video`, `imagen`, `galeria`, `galeria_con_texto`, `texto_con_banderas`, `advertencias`, `precios_referencia` (lista en `ServicioWebSeccion::$tiposPermitidos` y en `src/app/models/servicio-detalle.model.ts`; deben coincidir).
- La forma de `contenido_json` por tipo está en `especificaciones-api-servicio-por-id.md` y `especificaciones-servicios-web.md`.
- `aviso_final` puede ser `null`; si viene, el landing lo muestra en un modal antes de pasar al pago (`especificaciones-api-aviso-final-modal.md`).

### 4.7 `GET /api/promociones-vigentes`

Promociones con `estado = 1`, `fecha_inicio` nula o ya pasada y `fecha_fin` nula o futura, ordenadas por `orden` y luego `id` descendente.

```json
{
  "success": true,
  "total": 1,
  "data": [
    {
      "id": 4,
      "servicio": "liso HD",
      "titulo_publico": "Sistema Liso HD",
      "servicio_id": 2,
      "tipo_promocion": "descuento",
      "titulo": "Promo de fin de año",
      "subtitulo": null,
      "precio_promocion": null,
      "porcentaje_descuento": 20,
      "descripcion": null,
      "imagen_url": "https://dominio/storage/promociones/uuid.jpg",
      "boton_texto": "Reservar",
      "fecha_inicio": "2026-12-01",
      "fecha_fin": "2026-12-31",
      "orden": 1,
      "categoria": "SISTEMAS DE ALISADO / ANTI-FRIZZ",
      "items": [ { "contenido": "Incluye diagnóstico", "orden": 1 } ]
    }
  ]
}
```

- `tipo_promocion`: `descuento` (usa `porcentaje_descuento`), `precio_especial` (usa `precio_promocion`) o `combo` (cualquiera de los dos o ninguno).
- `fecha_fin` se guarda como fecha y hora a las 00:00: una promoción con `fecha_fin = 2026-12-31` deja de aparecer al empezar ese día.
- El landing navega a `/#/servicios/{servicio_id}` al pulsar el botón.
- La única autenticación que valida el backend es la firma HMAC. El `Authorization: Bearer` que describe `INSTRUCCIONES_API_PROMOCIONES.md` no se usa ([punto 8 de la sección 9](#9-diferencias-conocidas-y-pendientes)).

---

## 5. Agenda y cliente

### 5.1 `POST /api/agenda-web`

Cupos disponibles de un día para un tipo de servicio.

| Campo | Regla |
|---|---|
| `sede_id` | obligatorio, entero, debe existir en `sedes` |
| `fecha` | obligatoria, fecha válida |
| `tipo_servicio_id` | obligatorio, entero, debe existir en `tipo_servicio` |
| `servicio_id` | opcional, entero existente; si viene se calculan los recargos nocturnos de ese servicio |

Devuelve los cupos con `estado = 'DISPONIBLE'` y sin apartar (`apartado` nulo o 0) de esa fecha y tipo de servicio. Cada cupo es la fila completa de `agenda` más tres campos calculados:

```json
{
  "success": true,
  "data": [
    {
      "id": 1520,
      "fecha": "2026-12-30",
      "hora": "5:30pm",
      "tipo_servicio_id": 3,
      "servicio_id": null,
      "cliente_id": null,
      "abono_id": null,
      "estado": "DISPONIBLE",
      "asistio": null,
      "apartado": null,
      "observacion": null,
      "id_pago": null,
      "sede_id": 3,
      "created_at": "2026-12-01T15:00:00.000000Z",
      "updated_at": "2026-12-01T15:00:00.000000Z",
      "tiene_recargo": true,
      "recargo": 20000,
      "valor_abono": 50000
    }
  ]
}
```

- Hay **una fila por cupo**: si hay tres cupos a las `9:30am` llegan tres elementos. El landing se queda con uno por hora (`AgendaAdapter`).
- El orden es por el texto de `hora` descendente, no cronológico.
- `tiene_recargo` / `recargo`: salen de `servicio_web.recargos_nocturnos` (`[{hora, recargo}]`) comparando la hora sin espacios. Sin `servicio_id` siempre son `false` / `null`. El recargo es **informativo**: el landing lo muestra pero no lo suma al abono.
- `valor_abono`: el de `tipo_servicio`, repetido en cada cupo. El landing toma el del primer elemento como valor a cobrar.
- Sin cupos: `{"success":true,"data":[]}`.

Detalle del recargo en `especificaciones-api-agenda-web-recargo.md`.

### 5.2 `GET /api/cliente/{documento}`

`documento`: solo dígitos, entre 5 y 20.

| Caso | HTTP | Respuesta | Qué hace el landing |
|---|---|---|---|
| Cliente existe y puede agendar | 200 | `{"success":true,"message":"Cliente Encontrado","data":{...}}` | precarga el formulario |
| Cliente con calificación 4 o 5 | 200 | `{"success":false,"noAgendar":true,"message":"No es posible realizar una reserva...","data":[]}` | bloquea el flujo y muestra `message` |
| No existe | 200 | `{"success":false,"message":"No se encontró un cliente con estos datos.","data":[]}` | formulario vacío (cliente nuevo) |
| Documento inválido | 422 | `{"success":false,"message":"...","errors":{"documento":["..."]}}` | marca error de servidor |
| Error interno | 500 | `{"success":false,"message":"Ocurrió un error al procesar la solicitud."}` | marca error de servidor |

El orden de comprobación en el cliente es: `noAgendar === true` → bloqueado; `success === true` → existente; el resto → nuevo.

`data` es la fila completa de `clientes`: `id`, `documento`, `nombres`, `apellidos`, `telefono`, `fecha_nacimiento`, `whatsapp`, `instagram`, `correo`, `ciudad`, `direccion`, `estado`, `observacion`, `calificacion_id`, `membresia_id`, `created_at`, `updated_at`. El landing solo usa nombres, apellidos, teléfono, whatsapp, correo y fecha de nacimiento.

---

## 6. Pago con Bold

### 6.1 `POST /api/payment/generate-link`

Aparta el cupo y crea el link de pago.

| Campo | Regla |
|---|---|
| `tipo_servicio` | obligatorio (id de `tipo_servicio`) |
| `servicio` | obligatorio (id de `servicio`) |
| `sede` | obligatorio (id de `sedes`) |
| `fecha` | obligatoria; se normaliza a `YYYY-MM-DD` |
| `hora` | obligatoria; el texto exacto del cupo (`"9:30am"`) |
| `documento` | obligatorio, numérico, hasta 15 dígitos |
| `nombres`, `apellidos` | obligatorios, solo letras y espacios, máximo 50 |
| `valor_abono` | obligatorio, numérico, mínimo 1000 |
| `telefono` | opcional, 7 a 10 dígitos |
| `whatsapp` | opcional, máximo 20 caracteres: un número (7 a 15 dígitos, `+` inicial opcional) o un nombre de usuario de WhatsApp (3 o más letras, números, `.` o `_`, con al menos una letra y `@` inicial opcional). Ejemplos: `3003218560`, `@LUZMARINA123` |
| `correo` | opcional, correo válido cuyo dominio exista (se consulta DNS) |
| `fecha_nacimiento` | opcional; se normaliza a `YYYY-MM-DD` |
| `instagram`, `ciudad`, `direccion` | opcionales, texto (100, 100 y 200 caracteres) |

Pasos del servidor:

1. Valida los campos.
2. Rechaza si ese `documento` ya tiene una transacción `ACTIVE` o `PROCESSING`.
3. Busca un cupo `DISPONIBLE` y sin apartar con esa `fecha`, `hora`, `tipo_servicio` y `sede`.
4. Marca el cupo con `apartado = 1` y crea la fila en `transaccion_bold` (`PROCESSING`, vence en 10 minutos).
5. Pide el link a Bold: monto cerrado en COP, medios `PSE` y `CREDIT_CARD`, vencimiento a 10 minutos, `callback_url = CALLBACK_URL`.
6. Guarda el `LNK_...` en `transaccion_bold.link_pago` y pasa la transacción a `ACTIVE`.

**200 — éxito**

```json
{
  "success": true,
  "message": "Link Generado Exitosamente!",
  "data": { "url": "https://checkout.bold.co/LNK_ABC123XYZ", "transaction_id": 42 },
  "0": 200
}
```

- `data.url` es la página de pago de Bold. El identificador del link (`LNK_...`) no viene en un campo aparte: el landing lo extrae de la URL con `/LNK_[A-Za-z0-9_-]+/` y lo usa para validar y abandonar.
- `data.transaction_id` es el `id` interno de `transaccion_bold` (número), no el de Bold.
- La clave `"0": 200` es un residuo del código; ignorarla.

**Errores**

| HTTP | Cuerpo | Cuándo |
|---|---|---|
| 422 | `{"success":false,"message":"...","errors":["...","..."]}` | validación de campos (`message` es el primer error) |
| 422 | `{"success":false,"message":"El cliente con identificación N tiene una transacción en curso","errors":[]}` | hay otra transacción viva de ese documento |
| 422 | `{"success":false,"message":"La agenda seleccionada no se encuentra disponible","errors":[]}` | el cupo ya no está libre |
| 422 | `{"success":false,"errors":...}` | Bold rechazó la creación del link (se revierte el apartado) |
| 200 | `{"success":false,"errors":["Se ha producido un error N en la base de datos"],"errorMessage":"..."}` | error de base de datos |
| 500 | `{"success":false,"errors":["..."]}` | cualquier otra excepción |

El landing muestra `message` cuando existe. Los errores de validación lo traen desde el 2026-12-29 (antes el usuario veía un texto genérico).

### 6.2 `GET /api/payment/validate/{link}`

`{link}` es el `LNK_...`. Consulta el estado del pago y, si Bold ya lo confirmó, hace la reserva. Lo llaman el landing (polling), el webhook y el job; es idempotente una vez la transacción queda en un estado final.

| Situación | HTTP | Respuesta | Efecto en el servidor |
|---|---|---|---|
| La transacción ya no está `ACTIVE`/`PROCESSING` | 200 | `success: true`, `data.status` = estado guardado | ninguno |
| Bold dice `PAID` y el cupo sigue libre | 200 | `success: true`, `data.status: "PAID"` | crea o actualiza el cliente, crea el abono, agenda la cita, audita, envía correo |
| Bold dice `PAID` pero el cupo ya fue ocupado | 422 | `{"success":false,"message":"Disculpanos, tu pago fue confirmado pero la agenda ... ya no está disponible..."}` | marca la transacción `PAID`; requiere atención manual |
| Bold dice `ACTIVE` y el link ya venció | 200 | `success: true`, `data.status: "EXPIRED"` | libera el cupo |
| Bold dice otro estado distinto de `PAID` (`REJECTED`, `CANCELLED`...) | 200 | `success: true`, `data.status` = ese estado | libera el cupo y audita |
| Bold dice `ACTIVE` y el link **no** ha vencido | **422** | `{"success":false,"message":"El link LNK_x aun no ha vencido y la pasarela aun no ha confirmado la transaccion","data":[]}` | ninguno |
| Falla la consulta a Bold | 422 | `{"success":false,"errors":["..."]}` | ninguno |
| El link no existe en `transaccion_bold` | **500** | `{"success":false,"errors":["Undefined array key \"agenda_id\""]}` | ninguno |

`success: true` solo significa que la consulta terminó: **el resultado del pago está en `data.status`**.

Respuesta 200:

```json
{
  "success": true,
  "message": "El pago se ha procesado correctamente, tu agenda esta programada para el día: 2026-12-30 hora: 9:30am.",
  "data": {
    "transaction_id": "TXN-ABC123",
    "agenda": { "id": 1520, "fecha": "2026-12-30", "hora": "9:30am", "estado": "AGENDADO", "...": "fila completa de agenda" },
    "status": "PAID",
    "cliente": "María Pérez",
    "documento": "1234567890"
  }
}
```

Cuando el pago no es `PAID`, `message` es `"El pago no se ha procesado correctamente, por lo que la reserva de la agenda no se ha realizado."`. La respuesta del pago recién procesado trae además la clave residual `"0": 200`.

Qué queda escrito con un pago `PAID`:

- `clientes`: se crea o se actualiza por `documento` con los datos de la transacción; a un cliente nuevo se le pone la calificación por defecto y al existente se le conserva.
- `abonos`: `valor` = total cobrado por Bold, `medio_pago_id = 2`, `cuenta_pago_id = 2`, `verificado = 1`, `estado = 'APARTADO'`, `referencia_pago` = id de transacción de Bold.
- `agenda`: `estado = 'AGENDADO'` con cliente, abono y servicio.
- `transaccion_bold`: `PAID`, con id de transacción, medio de pago y fecha.
- `auditoria` y correo `ConfirmacionReserva` (solo si la transacción tiene correo).

Comportamiento del landing (`validar-pago.component.ts`): consulta al entrar y cada 5 segundos, hasta 24 veces. Termina cuando `data.status` es `PAID`, `REJECTED`, `CANCELLED` o `EXPIRED`. Un error 4xx (salvo 408 y 429) lo trata como definitivo y muestra "No fue posible verificar tu pago"; un 5xx o un fallo de red lo trata como pasajero y sigue consultando. A los 2 minutos sin estado final muestra un aviso de tiempo agotado.

### 6.3 `GET /api/payment/abandon/{link}?token={APP_TOKEN}`

Libera un cupo cuando el usuario abandona el pago. No usa HMAC: compara el `token` de la query con `APP_TOKEN` en claro.

| HTTP | Respuesta | Cuándo |
|---|---|---|
| 400 | `{"success":false,"message":"No autorizado"}` | token ausente o distinto |
| 200 | `{"success":true,"message":"Sin cambios"}` | no hay transacción `ACTIVE`/`PROCESSING` con ese link |
| 200 | `{"success":true,"message":"Reserva liberada"}` | cupo devuelto a `DISPONIBLE` y transacción en `ABANDONED` |
| 500 | `{"success":false,"message":"Error interno"}` | excepción |

Solo acepta `GET`. Ver el [punto 3 de la sección 9](#9-diferencias-conocidas-y-pendientes): el landing lo llama con `sendBeacon`, que envía `POST`.

### 6.4 `GET /api/payment/debug-expire/{link}?token={APP_TOKEN}`

Diagnóstico manual del vencimiento de una transacción. Token incorrecto: **401**. Link inexistente: 404 `{"success":false,"message":"Transacción no encontrada"}`.

```json
{
  "link_pago": "LNK_ABC123XYZ",
  "payment_status": "ACTIVE",
  "now": "2026-12-29 10:05:00",
  "expiration_date": "2026-12-29 10:12:00",
  "is_expired": false,
  "diff_seconds": 420,
  "diff_human": "Vence en 420 segundos"
}
```

### 6.5 `POST /api/webhook-bold`

Lo llama Bold. Cabecera `x-bold-signature` = HMAC-SHA256 en hexadecimal de `base64(cuerpo crudo)` con `BOLD_SECRET_KEY`.

Del cuerpo se leen `type` y `data.metadata.reference`.

| Caso | HTTP | Respuesta |
|---|---|---|
| Firma incorrecta | 400 | `{"success":false,"errors":["Firma inválida"]}` |
| Referencia ausente o que no empieza por `LNK` | 200 | `{"success":false,"message":"Referencia inválida"}` |
| `type` distinto de `SALE_APPROVED` | 200 | `{"success":true,"message":"Evento ignorado"}` |
| `SALE_APPROVED` con referencia `LNK...` | 200 | `{"success":true,"message":"Webhook recibido"}` y luego ejecuta la validación de 6.2 |

Se responde a Bold antes de procesar, porque Bold exige respuesta en menos de 2 segundos.

### 6.6 Regreso desde Bold (`CALLBACK_URL`)

Al terminar el pago, Bold redirige el navegador a `CALLBACK_URL` con `?bold-order-id=LNK_xxx&bold-tx-status=...`. Esa URL debe ser una ruta del backend que redirija a `{landing}/#/validar-pago?bold-order-id=LNK_xxx&bold-tx-status=...`; el landing solo lee `bold-order-id`.

En `routes/web.php` hay dos rutas, que solo reenvían esos dos parámetros: `/bold-callback` (producción, `CALLBACK_URL=https://sos.fhernandez-dev.com/bold-callback`) redirige a `https://soscentrocapilar.com/#/validar-pago`, y `/prueba-bold` (local) redirige a `http://localhost:4200/#/validar-pago`. Hasta el 2026-12-29 `/bold-callback` existía solo en el servidor.

En las pruebas del 2026-12-29 (sandbox) Bold devolvió `bold-order-id` vacío dos veces seguidas, y la documentación de Bold no menciona ese parámetro para el Link de pagos. Con el identificador vacío el landing muestra "No se encontró el identificador de la transacción" aunque el pago esté aprobado. Ver `plan-mejoras-pasarela-bold.md` (repositorio appsos).

### 6.7 Job `ValidarTransaction`

`php artisan schedule:run` lo ejecuta cada minuto. Por cada transacción `ACTIVE` o `PROCESSING` ya vencida consulta a Bold: si está pagada ejecuta la validación de 6.2; si no, libera el cupo y la marca `EXPIRED`. Si Bold confirma el pago pero la validación no logra procesarlo, la deja en `PAID_PENDING` para revisión manual.

### 6.8 Estados de `transaccion_bold.payment_status`

| Estado | Significado | Cupo de agenda |
|---|---|---|
| `PROCESSING` | fila creada, link aún no generado | apartado |
| `ACTIVE` | link generado, esperando pago | apartado |
| `PAID` | pago confirmado | `AGENDADO` (salvo el caso de cupo ya ocupado) |
| `EXPIRED` | venció sin pago | liberado |
| `REJECTED`, `CANCELLED`, otros | estado devuelto por Bold | liberado |
| `ABANDONED` | liberado por 6.3 | liberado |
| `PAID_PENDING` | Bold cobró pero la reserva no se pudo completar | revisar a mano |

Las transacciones se consultan en el ERP en `/transacciones-bold` (permiso `admin-bold`).

---

## 7. Registro de errores del landing

### `POST /api/frontend-logs`

Sin autenticación; 10 por minuto por IP. Responde **204** sin cuerpo, también cuando falla al guardar.

| Campo | Regla | Columna en `frontend_logs` |
|---|---|---|
| `id` | opcional, texto ≤ 36 (UUID del navegador) | `frontend_id` (única; un reenvío con el mismo `id` no duplica) |
| `ts` | opcional, fecha ISO | `ts` |
| `ts_local` | opcional, ≤ 60 | `ts_local` |
| `session` | opcional, ≤ 36 | `session_id` |
| `type` | **obligatorio**, ≤ 30 | `type` |
| `message` | **obligatorio** | `message` |
| `stack` | opcional | `stack` |
| `url` | opcional, ≤ 500 | `url` |
| `httpDetails` | opcional, objeto `{method, requestUrl, status, statusText}` | `http_method`, `http_url`, `http_status` |
| `userAgent` | opcional, ≤ 500 | `user_agent` |
| `extra` | opcional, objeto | `extra` (JSON) |

El servidor agrega `ip` y `created_at`. Tipos que envía el landing: `js_error`, `promise_rejection`, `http_error`, `stuck_loading`, `angular_error`.

El landing envía con `fetch` y `keepalive` (fuera de `HttpClient`, sin interceptores) a `environment.logUrl`; si esa variable está vacía no envía nada. Guarda además las últimas 50 entradas en `localStorage` (`fe_log_queue`). Implementación en `backend-frontend-logs.md`.

---

## 8. Variables de entorno

**Backend (`.env` de appsos)** — el código las lee con `env()` directo, por eso no se usa `config:cache`.

| Variable | Uso |
|---|---|
| `APP_TOKEN` | secreto de la firma HMAC y token de `abandon` / `debug-expire` |
| `BOLD_URL` | base de la API de Bold (se le agrega `/online/link/v1`) |
| `BOLD_TOKEN` | llave de la API de Bold (`Authorization: x-api-key ...`) |
| `BOLD_SECRET_KEY` | llave para verificar la firma del webhook |
| `CALLBACK_URL` | URL a la que Bold devuelve al usuario después de pagar |
| `MAIL_*` | envío del correo de confirmación |

**Landing (`src/app/environments/env.dev.ts`)**

| Clave | Uso |
|---|---|
| `baseUrl` | URL del backend, con `/` final |
| `APP_TOKEN` | mismo valor que en el backend |
| `logUrl` | URL completa de `frontend-logs`; vacío desactiva el envío |
| `urlBold`, `tokenBold` | sin uso en el código |

Los valores no se documentan aquí.

---

## 9. Diferencias conocidas y pendientes

Encontradas al comparar el código de los dos repositorios el 2026-12-29. Ninguna está corregida, salvo las que lo dicen.

**Afectan el flujo de pago**

1. **Validar un pago que sigue en curso responde 422 y el landing lo toma como error definitivo.** Mientras Bold reporta `ACTIVE` y el link no ha vencido, `paymentValidate` devuelve 422 (`PaymentController.php`, condición de la línea 260). El landing consulta en cuanto entra a `/validar-pago`, cuando el usuario apenas está pagando en la otra pestaña, y ante un 4xx detiene el polling con "No fue posible verificar tu pago". Solo funciona si el webhook confirma antes de la primera consulta. Descrito en `bug-payment-validate-422.md` (repo del landing), con la corrección propuesta: responder 200 con `data.status: "ACTIVE"`.
2. **Validar un link inexistente responde 500.** Se lee `$payment_data['agenda_id']` antes de comprobar si la transacción existe (`PaymentController.php`, línea 228). El landing lo trata como error pasajero y consulta durante 2 minutos.
3. **El abandono nunca libera el cupo.** El landing usa `navigator.sendBeacon`, que siempre envía `POST`, y la ruta solo acepta `GET`: responde **405**. El cupo queda apartado hasta que el job lo expira (unos 10 minutos) y, mientras tanto, el mismo documento recibe "tiene una transacción en curso" si intenta reservar de nuevo.
4. **`ABANDONED` y `PAID_PENDING` no son estados finales para el landing.** Si la validación devuelve uno de ellos, sigue consultando hasta agotar los 2 minutos.
5. **El valor del abono lo decide el cliente.** `generate-link` cobra el `valor_abono` que recibe, con el único control de que sea mayor o igual a 1000; no lo compara con `tipo_servicio.valor_abono` ni suma el recargo nocturno.
6. **El webhook sin cabecera de firma responde 500** (`hash_equals` recibe `null`) en lugar de 400.

**Afectan datos y catálogo**

7. **`agenda-web` valida `sede_id` pero no filtra por él**, mientras que `generate-link` sí busca el cupo por sede. Hoy no se nota porque todos los cupos se crean con `sede_id = 3`.
8. **Secretos en el landing.** `APP_TOKEN` viaja en el bundle del navegador (es inherente a este esquema: la firma evita el uso casual, no a quien inspeccione el código). Además `promociones.service.ts` lo envía en claro en `Authorization: Bearer`, cabecera que el backend no lee, y `env.dev.ts`, que está versionado en git, contiene `tokenBold` y `urlBold`, que el código no usa.
9. **`categorias-por-sede` no filtra `servicio.estado`**: un servicio desactivado pero publicado aparece en el listado y luego su detalle responde 404.
10. **`GET /sedes/{ciudad_id}` es público** y devuelve `documento_responsable` y `nombre_responsable`.
11. **`CategoriasAdapter` descarta `tipo_servicio`**: lee `tipo_servicio_id`, que la respuesta no trae. El valor del abono llega al flujo por `agenda-web`.

**Formato y validación**

12. Las respuestas de éxito de `generate-link` y `validate` traen la clave residual `"0": 200`, y los errores de base de datos en esos dos endpoints responden HTTP 200 con `success: false`.
13. `nombres` y `apellidos` se validan con máximo 50 caracteres pero las columnas de `transaccion_bold` y `clientes` son de 30.
14. **Fechas en UTC.** El landing envía objetos `Date`, que se serializan como `2026-12-30T05:00:00.000Z`; el backend toma la fecha de ese texto sin convertir zona horaria. Con fechas elegidas en el calendario (medianoche local) coincide, pero la consulta inicial de `agenda-web` usa la hora actual y, después de las 7:00 p. m. en Colombia, pide el día siguiente.
15. **Corregido el 2026-12-29.** `whatsapp` exigía exactamente 10 dígitos: fallaba con un teléfono de 7 dígitos (el landing envía el teléfono como WhatsApp cuando este va vacío) y con los clientes que el ERP tiene guardados con usuario de WhatsApp (`@NOMBRE`). Ahora acepta número o usuario (ver 6.1). Queda pendiente en el landing: el campo WhatsApp es `type="tel"`, así que en el celular solo ofrece el teclado numérico y no deja escribir un usuario.

**Documentos desactualizados**

16. `especificaciones-api-agenda-web-flujo-completo.md`: la respuesta de `GET /api/sedes/{id}` (es un arreglo plano filtrado por ciudad), el body de `agenda-web` (los campos son `sede_id`, `tipo_servicio_id`, `servicio_id`), el formato de la hora (`"9:30am"`, no `"09:00:00"`), el estado `ACTIVE` en la validación (hoy es un 422) y el uso de `sendBeacon` para abandonar.
17. `INSTRUCCIONES_API_PROMOCIONES.md` (solo en el landing): la autenticación es HMAC, no `Authorization: Bearer`.
18. **Corregido el 2026-12-29.** La ruta `/bold-callback` de la que hablan `analisis-errores-bold-callback-backend.md` y `plan-fix-redireccion-bold-safari.md` existía solo en el servidor de producción; ya está en el repositorio del backend.
19. Las copias de `especificaciones-api-servicio-por-id.md`, `especificaciones-api-servicios-frontend.md`, `especificaciones-servicios-web.md` y `backend-frontend-logs.md` difieren entre los dos repositorios. La de appsos tiene lo más reciente de las tres primeras (sección `imagen`, `web.duracion`, `white-space: pre-wrap`); la del landing tiene lo más reciente de `backend-frontend-logs.md` (columna `frontend_id`, que es lo que hace el código).

---

## 10. Cómo cambiar la API sin romper el landing

- Un campo nuevo en una respuesta no rompe nada; quitar o renombrar uno sí: revisar el modelo en `src/app/models/` y el adaptador en `src/app/adapters/`.
- Un endpoint nuevo bajo `validar_token` no necesita nada especial en el landing: el interceptor firma todo lo que salga por `HttpClient`.
- Cambiar un código HTTP en `validate` cambia el polling (ver 6.2): 4xx lo detiene, 5xx lo mantiene.
- Un `tipo_seccion` nuevo se agrega en `ServicioWebSeccion::$tiposPermitidos`, en `TipoSeccion` (`servicio-detalle.model.ts`) y en `seccion-renderer`.
- Renombrar un estado de `payment_status` obliga a revisar `ESTADOS_FINALES` y `getMensajeEstado()` en `validar-pago.component.ts`.
- Después de cualquier cambio, actualizar este archivo en los dos repositorios.

---

## 11. Documentos relacionados

| Documento | Tema | Dónde está |
|---|---|---|
| `especificaciones-api-categorias-por-sede.md` | categorías, orden y slug | ambos |
| `especificaciones-api-servicio-por-id.md` | detalle del servicio y `contenido_json` por tipo de sección | ambos (más reciente en appsos) |
| `especificaciones-api-servicios-frontend.md` | `servicios-por-categoria` y guía de componentes | ambos (más reciente en appsos) |
| `especificaciones-servicios-web.md` | modelo de datos del módulo de servicios web | ambos (más reciente en appsos) |
| `especificaciones-api-agenda-web-recargo.md` | recargos nocturnos | ambos |
| `especificaciones-api-aviso-final-modal.md` | modal `aviso_final` | ambos |
| `especificaciones-api-agenda-web-flujo-completo.md` | flujo de agenda y pagos (desactualizado, ver 9.16) | ambos |
| `backend-frontend-logs.md` | implementación de `frontend-logs` | ambos (más reciente en el landing) |
| `INSTRUCCIONES_API_PROMOCIONES.md` | promociones (autenticación desactualizada) | landing |
| `bug-payment-validate-422.md` | análisis del 422 en la validación | landing |
| `analisis-errores-bold-callback-backend.md` | error 400 en el regreso desde Bold | landing |
| `plan-fix-redireccion-bold-safari.md` | apertura de Bold en Safari | landing |
