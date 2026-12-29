# CLAUDE.md — Landing de reservas SOS (`reservas_online`)

Sitio público de SOS Centro Capilar (Colombia, moneda COP) para ver servicios y promociones, elegir un horario y apartar la cita pagando un abono con Bold. No tiene backend propio: todo sale de la API del sistema interno **appsos** (Laravel, otro repositorio; en local `c:\laragon\www\appsos`, `http://appsos.test/`).

Trabajar y responder en **español**. El dueño (git `julianR92`) dirige los cambios con archivos `plan-*.md` en la raíz, que son la especificación: corregir el plan con sus aclaraciones, implementarlo completo y probar el flujo.

## API del backend

**La referencia es `especificaciones-api-reservas-online.md`**: todos los endpoints, la firma HMAC, las respuestas reales, el flujo de pago y la lista de diferencias conocidas entre este landing y el backend (sección 9). El mismo archivo está en la raíz de appsos; si cambia la forma de consumir la API, actualizarlo en los dos repositorios.

Los demás `especificaciones-*.md`, `backend-frontend-logs.md` e `INSTRUCCIONES_API_PROMOCIONES.md` detallan funcionalidades puntuales y algunos están desactualizados (la referencia dice cuáles). `bug-payment-validate-422.md`, `analisis-errores-bold-callback-backend.md` y `plan-fix-redireccion-bold-safari.md` son análisis de incidentes del flujo de pago.

Antes de cambiar cómo se llama un endpoint, leer el controlador en appsos: la documentación describe el comportamiento, pero el código del backend manda.

## Stack

- Angular 20 con componentes standalone, signals y `rxResource`; `zone.js`; TypeScript estricto (`strict`, `strictTemplates`).
- Angular Material (tema `azure-blue`) + Bootstrap 5 + SweetAlert2. Estilos en SCSS; fuentes Raleway/Outfit y Material Symbols por CDN en `src/index.html`.
- `crypto-js` para la firma HMAC de las peticiones.
- Rutas con `HashLocationStrategy` (todas bajo `/#/`) y `<base href="./">`, así el build funciona desde cualquier carpeta. Locale `es-CO`.

## Comandos

```bash
npm start        # ng serve, http://localhost:4200
npm run build    # producción → dist/reservas_online/browser
```

- No hay pruebas (ningún `*.spec.ts`): `ng test` no verifica nada. Un cambio se comprueba con `npm run build` (compila con plantillas estrictas) y recorriendo el flujo en el navegador.
- Existe `.eslintrc` pero ESLint no está instalado ni hay script de lint. Prettier (`.prettierrc`): 2 espacios, comillas simples, ancho 100.
- El proceso de despliegue no está documentado en el repositorio; `dist/` no se versiona.

## Entorno

Solo existe `src/app/environments/env.dev.ts`, sin variantes por ambiente: para trabajar contra el backend local se cambia a mano la línea de `baseUrl` (termina en `/` y no incluye `api`). Revisar que no quede apuntando a local antes de construir para producción.

Ese archivo está versionado y contiene `APP_TOKEN` (el secreto de la firma) y `tokenBold`: no copiar sus valores a documentos, mensajes ni salidas de comandos. `logUrl` vacío desactiva el envío de errores al backend.

## Estructura

```
src/app/
  app.routes.ts · app.config.ts      rutas y proveedores (interceptores, locale, manejador de errores)
  public/pages/                      una carpeta por pantalla
  shared/components/                 header, header-promo, calendar, cliente-dialog, loading, árbol de temporada
  shared/services/                   un servicio por recurso de la API
  shared/interceptors/               loading + firma HMAC
  shared/errors/                     GlobalErrorHandler
  models/ · adapters/                tipos de la API y funciones que normalizan las respuestas
public/                              imágenes; se sirven desde la raíz del sitio
```

## Flujo de pantallas

| Ruta | Componente | Qué hace |
|---|---|---|
| `/` | `inicio` | fija la ciudad Bucaramanga (`id 1`) y toma la primera sede |
| `/categorias` | `categoria` | categorías de la sede |
| `/servicios` | `servicios` | servicios de una categoría |
| `/servicios/:id` | `servicio-detalle` + `seccion-renderer` | detalle con secciones dinámicas |
| `/promociones` | `promociones` | promociones vigentes; lleva a `/servicios/:id` |
| `/horario` | `horario` + `calendar` | día y hora; muestra el modal `aviso_final` |
| `/detalle-pago` | `detalle-pago` | busca el cliente por documento, formulario y creación del link de Bold |
| `/validar-pago` | `validar-pago` | consulta el estado del pago cada 5 s (máximo 2 minutos) |

El estado viaja entre pantallas por tres vías, y las tres hay que tenerlas en cuenta al tocar la navegación:

- **`state` del router** (`servicio`, `sede`, `categoria`, `valor_abono`, `datosCita`): se pierde al recargar la página.
- **Signals de los servicios** (`ServiciosService.sedeSeleccionada`, `servicioSeleccionado`, `selectedDate`, `valorAbono`; `ClientesService.documento`; `AgendaService.currentPaymentLink`): al cambiar el signal, el `rxResource` vuelve a pedir los datos.
- **`localStorage`**: `ciudadSeleccionada`, `servicio`, `valorAbono`, `aviso_final`, `servicio_reservado`, `fe_log_queue`. `AppComponent` borra `servicio` y `valorAbono` al arrancar.

## Cómo se habla con la API

- Cada servicio expone un `rxResource` y `computed` de solo lectura; las respuestas pasan por un adaptador de `adapters/` que las convierte al modelo.
- El interceptor `ValidarToken` firma todo lo que sale por `HttpClient` con el header `X-APP-TOKEN`, salvo las URL que contienen `{baseUrl}ciudades`, `{baseUrl}sedes` o `api/payment/abandon/`. Un endpoint nuevo bajo `/api` no necesita nada más. La firma usa `JSON.stringify(req.body)`: el cuerpo debe enviarse como objeto, no como texto ya armado.
- El interceptor `LoadingInterceptor` muestra el spinner global y registra los errores HTTP.
- `LoggingService` guarda los errores en `localStorage` y los envía a `logUrl` con `fetch` (a propósito fuera de `HttpClient`, para no pasar por los interceptores). Registrar un error nunca debe romper el flujo.

## Reglas de negocio que viven aquí

- Sede por defecto `DEFAULT_SEDE_ID = 3` (`servicios.service.ts`) y ciudad por defecto en `inicio.component.ts`.
- `horario.component.ts`: las horas llegan como texto (`"9:30am"`) y se ordenan aquí; un cupo de hoy se oculta si pasó hace más de 60 minutos; el servicio con id `7` (ADN Capilar) tiene bloqueada la hora de las 6:00 p. m. ciertos días de la semana.
- El valor del abono sale del campo `valor_abono` de la respuesta de `agenda-web`. El recargo nocturno solo se muestra, no se suma.
- `detalle-pago.component.ts`: la pestaña de Bold se abre de forma síncrona en el clic (requisito de Safari) y luego se le asigna la URL; si el navegador no deja abrirla, se redirige en la misma pestaña. En navegadores embebidos (Instagram, Facebook, WhatsApp) se bloquea el envío y se pide abrir en Safari o Chrome.
- `validar-pago.component.ts`: estados finales `PAID`, `REJECTED`, `CANCELLED`, `EXPIRED`. Un error 4xx detiene la consulta como fallo definitivo; un 5xx o un fallo de red la mantiene.
- El orden de categorías y servicios lo garantiza el servidor: no reordenar en el cliente.

## Cosas que hoy no funcionan como se espera

Detalle en la sección 9 de la referencia de la API. Las que afectan directamente a este código:

- La validación del pago responde 422 mientras el pago sigue en curso, y aquí eso detiene la consulta con un mensaje de error.
- El abandono usa `navigator.sendBeacon`, que envía `POST`, y la ruta del backend solo acepta `GET`: nunca libera el cupo.
- `promociones.service.ts` envía `APP_TOKEN` en claro en `Authorization: Bearer`; el backend no lee esa cabecera.
- Las fechas se envían como objetos `Date` (se serializan en UTC); conviene enviar `YYYY-MM-DD`.

## Convenciones

- `.github/copilot-instructions.md` es la guía de estilo de Angular para código nuevo: componentes standalone, signals y `computed`, `ChangeDetectionStrategy.OnPush`, control de flujo nativo (`@if`, `@for`), `inject()` en lugar de constructor, `input()` / `output()`, enlaces `class` / `style` en lugar de `ngClass` / `ngStyle`, evitar `any`.
- El código existente no la cumple del todo (inyección por constructor, `any` en adaptadores): al editar un archivo respetar su estilo y no reescribirlo si no lo piden.
- Lógica en el `.ts`, estilos en el `.scss` y plantilla en el `.html` de cada componente.
- Los textos que ve el usuario van en español.

## Git

- Rama de trabajo `fhernandez`, principal `main`. Commits en español con formato `feat(descripcion)` / `fix(descripcion)`.
- No hacer commit ni push sin que lo pidan.

## Código sin uso

No tocar ni "limpiar" salvo que lo pidan, y no tomarlo como referencia: `HomeComponent` y `card-sedes` (la ruta está comentada), `card-sede`, `footer`, `adapters/tipoServicios.adapter.ts`, `models/bold.model.ts`, las claves `urlBold` / `tokenBold` del entorno y las imágenes `old_*` de `public/`.
