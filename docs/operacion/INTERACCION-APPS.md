# Cómo interactuar con las apps (Booking · Nova Inns · Airbnb)

> Todo lo aprendido en las sesiones del 14–17 nov 2026, **incluidos los errores ya
> cometidos, para no repetirlos.**
> Complementa: `PLAYBOOK-RESERVAS.md` (flujo de reservas) y
> `~/Documents/nova/job-applications/navegador-booking.md` (setup Playwright).
> Creado: 17 nov 2026.

---

## 0. Reglas de oro de este documento

1. **Antes de actuar, lee §4 (errores ya cometidos).** Todo lo que está ahí ya
   me pasó una vez.
2. Si algo no cuadra → **para y avisa al usuario**, no improvises.
3. Booking/Airbnb = **solo lectura** salvo orden del usuario. App Nova Inns =
   cambios solo por la interfaz, **nunca** tocando Mongo.
4. **Nunca leas `.env`, contraseñas ni credenciales** — el usuario lo rechaza.
   Login = clics en botones precargados.
5. **Al terminar la tarea, borra tus capturas/PNG** y los artefactos de
   sesión (`.playwright-mcp/*.yml`, `*.log`) — **no dejar basura**. Verificar
   con un `ls` antes de dar el trabajo por cerrado.

### ⚠️ ¿A qué herramienta aplica esto?

- **Aplica a todo (Playwright y Claude in Chrome):** el login por clics, la
  navegación anti-baneo de Booking, las reglas de oro, los formatos de
  observaciones y notas, verificar choques en la otra plataforma, y los errores
  de *lógica* (banner ≠ listado, nunca "Substituir", nunca "Borrar", esperar a
  que cargue una tabla antes de concluir).
- **Las técnicas de inspección son SOLO de Playwright** (`browser_snapshot` con
  `ref`, `browser_evaluate`, `row.click()` por JS, `browser_wait_for`, errores
  de `scale`/`regex`, etc.). **Claude en Chrome (extensión) NO necesita nada de
  eso:** ve la pantalla y hace clic directo **sin inspeccionar elementos** —
  esos workarounds solo aplican cuando controlas el navegador con Playwright.
  Si estás en Claude in Chrome, ignora los trucos de `evaluate`/`ref` y sigue
  solo las reglas de comportamiento.

---

## 1. Booking.com (extranet)

### 1.1 Login — solo clics en botones azules

1. Abrir `https://admin.booking.com` (el home; las credenciales ya están en Chrome).
2. Redirige a `account.booking.com/sign-in` → clic **Siguiente**.
3. Si pide contraseña: viene precargada → clic **Iniciar sesión**.
   **Nunca** escribir la contraseña ni usar autocompletar.
4. Cae en `.../groups/home/index.html`.

- **Pantalla "Verifica tu identidad" (`auth-assurance`):** puede salir sola al
  navegar. **Espera 5–10 s** y se resuelve sola. Si pide código/método →
  **pausa y dile al usuario** que lo complete y te avise "listo".
- La sesión depende del `ses=<hash>` en la URL: si caduca, **repite el login
  (2 clics)**, no fuerces URLs.

### 1.2 Navegación anti-baneo (clic, clic, clic)

- **CERO URLs directas al extranet.** Nada de `search_reservations.html?...`,
  `calendar/index.html?...` ni parámetros `date_from=` / `dateTo=`, aunque
  tengas el `ses` a mano. Es patrón de bot → riesgo de bloqueo.
- Ruta: home → **clic en el menú** (Reservas, Calendario y precios, Inicio…) →
  **filtros en pantalla** (Fecha de / Del / Al → botón **Mostrar**).
- Como una persona: una acción a la vez, esperando que cargue cada pantalla.
  Clic → espera → clic. Sin ráfagas.

### 1.3 Consultar reservas por fechas

1. Menú **Reservas**. Desde el grupo ves ambos alojamientos; para ver solo uno,
   clic en su nombre/ID y luego en su menú **Reservas**.
2. Filtros:
   - **Fecha de**: `Check-in` · `Reserva` · `Check-out` · `Factura` ·
     `Estancia` (`Estancia` = reservas que se hospedan en el rango; ideal para
     "¿qué ocupa estas noches?").
   - **Del / Al**: clic en el campo → calendario → clic **inicio** y luego
     **fin** (un clic en día suelto *reinicia* la selección → repetir).
   - Clic **Mostrar**.
3. **Esperar el `loading`:** la tabla llega **vacía** con filas placeholder.
   Esperar 3–4 s y releer antes de concluir nada.
4. Columnas por apartamento: Huésped · Check-in · Check-out · Habitación ·
   Fecha de reserva · Estado · Precio · Comisión · Número de reserva.
   Por grupo: ID · Alojamiento · Ubicación · Cliente · Check-in · Check-out ·
   Estado · Importe total · Comisión · Número de reserva · Fecha de reserva.
5. Estados: `OK` · `Cancelada` · `No presentado` · `No pagado` (pueden
   combinarse: "No presentado No pagado").
6. **Regla de noches:** la reserva ocupa la noche N→N+1 si
   `check-in ≤ N` y `check-out > N`. El check-out del día N **no** ocupa esa
   noche. Para cubrir varias noches: **Del** ≈ 1 mes antes, **Al** = última
   noche objetivo.

### 1.4 Datos de la cuenta

- Cuenta: Betzabe Rodriguez Arevalo (cuenta principal).
- **Catedral Alfa** — hotel_id `17532173` — Calle 15 # 10-47 3, Zipaquirá.
- **FullLife Beta** — hotel_id `16179875` — Calle 14 # 10-08, Zipaquirá.
- Comisión Booking: **15%**.

### 1.5 Detalle de reserva y perfil del huésped [PW]

**Cómo llegar (probado 17 nov 2026):**

1. En la lista, el nombre/número de reserva es un `<a target="_blank">` →
   **en esta configuración la pestaña nueva NO se abre** (ni con click, ni con
   JS click, ni esperando `popup`). Solución: leer el `href` del propio enlace
   que puso Booking y hacer `page.goto(a.href)` — es la misma URL que generaría
   el click, no es un deep link inventado.
2. **Filtro de fechas del grupo** (funcionó): el datepicker no acepta click
   normal (timeout "not stable") ni se abre con JS events. Con
   `browser_run_code_unsafe`:
   - `page.click('#peg-reservations-ranged', { force: true })` para abrir, y
     clic en los días (19 → 19), **o**
   - `page.fill('#peg-reservations-ranged', '2026-11-19 — 2026-11-19')`
     (formato ISO con guion largo **—**).
   - **Ojo:** si el calendario queda abierto **tapa el botón** "Mostrar
     reservas" (los clicks caen encima del popup) → `Escape` primero y luego
     `click({ force: true })` en `button[data-test-id="search-reservations-btn"]`.
3. En la extranet **casi todo da timeout "not stable"** (elementos con
   animación permanente) → todos los clicks van con `{ force: true }` o
   `el.click()` de JS dentro de `browser_run_code_unsafe`.

**Perfil del huésped (la "info del user" que va en observaciones):**

- En la página de la reserva, el **nombre del cliente es un
  `button.bui-link--primary`** (no es un link) → clic abre el modal
  **"Sobre <NOMBRE>"** con:
  - **Historial:** estancias completadas (ej. "6-10 estancias"), año de alta
    ("Se unió a Booking.com en 20XX"), "nunca cancela / siempre check-in",
    informes de mal comportamiento.
  - **Tipo de viaje** (ej. "Viaje de trabajo").
  - **"Aceptó tus normas de la casa, condiciones de cancelación y horas de
    check-in/out"**.
  - Botón **"Mostrar el número de teléfono"** → hay que clicarlo con JS
    (`el.click()`, el click normal no entra) y aparece el teléfono (ej.
    formato +351 ...).
- Del resto de la página: email `...@guest.booking.com`, idioma preferido,
  canal, IATA/TIDS, fechas, noches, personas, precio total.
- El país **no siempre** sale en el modal (a <Huésped D> no lo mostró).
- Aviso que trae el modal: "el acceso a esta información caducará el
  <fecha>" → **copiar los datos de una vez**.

**Chat con el huésped (en la misma página de la reserva):**

- El hilo está en la **ancla `#res-guest-messaging`** ("Conversación con el
  cliente") de la página de detalle: hace `scrollIntoView()` y léelo ahí —
  no hace falta ir al inbox de mensajes.
- Trae fecha, hora, texto de cada mensaje y el estado (**Entregado**). Ojo con
  la nota de Booking: "Las respuestas de este chat incluyen contenido
  generado por IA…".

**Lo que va en Observaciones de la app** (así quedó en el ejemplo real):

```
Perfil Booking (17 nov 2026): 6-10 estancias completadas · se unió a Booking en 2024 · nunca cancela, siempre hizo check-in · sin informes de mal comportamiento.
Tipo de viaje: Viaje de trabajo.
Aceptó normas de la casa, condiciones de cancelación y horas de check-in/out.
Tel: +351 934 201 693
```

(Usar el setter nativo + eventos `input`/`blur` para escribir en el textarea
Angular de la app — truco de §2.1/playbook — y **Guardar**.)

---

## 2. App Nova Inns (reservation.nova-inns.pro)

### 2.1 Rutas y lectura

- El navegador del usuario **ya tiene la sesión abierta**; si pide login, pedir
  al usuario (nunca meter credenciales).
- **URL de lista:** `/bookings?year=2026&month=10` → **el mes va de 0 a 11**
  (0 = enero, **noviembre = 10**).
- Detalle: `/bookings/<id>` · alta: `/bookings/new` · edición: `/bookings/<id>/edit`.
- **Leer rápido [PW]:** `browser_evaluate` con `document.body.innerText` (o
  las filas de la tabla) en vez de snapshots YAML gigantes. *(En Claude in
  Chrome basta con leer la pantalla.)*
- La lista es una **tabla con filas `tr.clickable`**; cada fila abre el detalle
  (en Playwright, si el click directo da timeout, usar `row.click()` de JS — §2.3).

### 2.2 Lo que se verifica en cada reserva

- Fechas (check-in/check-out), noches, # de huéspedes, **Precio base**
  (= "importe sujeto a comisión" de Booking), recibo/pendiente, estado
  (`PENDIENTE`/`CHECK-IN`/`CHECK-OUT`), pago (`PAGADO`/`FALTA PAGO`).
- **Observaciones** deben traer (formato del playbook): ID de reserva Booking,
  total, comisión, fecha de reserva, huéspedes, cancelación, perfil del huésped
  y líneas **OJO** si algo no cuadra (ej. anticipación > 1 mes).

### 2.3 Errores ya cometidos en la app (NO repetir)

- ❌ **[PW]** `browser_click` sobre la fila falla con timeout ("waiting for
  element to be visible, enabled and stable") por las animaciones de Angular →
  usar `browser_evaluate` y `row.click()` de JavaScript. *(En Claude in Chrome
  no aplica: clic directo sobre la fila.)*
- ❌ **Nunca clicar los botones de la fila "Pago" y sobre todo "Borrar"** —
  "Borrar" **elimina la reserva**. Si se abre un diálogo de confirmación →
  Cancelar.
- ❌ No registrar pagos ni borrar reservas canceladas/no-show: eso lo hace el
  usuario (reglas 5–6 del playbook).

---

## 3. Airbnb (pt.airbnb.com — interfaz en portugués)

### 3.1 IDs de listados (verificados 17 nov 2026)

| Anuncio | listingId |
|---|---|
| **Apto FullLife Beta El Centro Todo a Mano** | `1667621717535964747` |
| **Apto Catedral Alfa NovaInns** | `1799712731279041219` |
| Apartamento Sal Gamma NovaInns | no publicado ("Pronto para publicar") — **NO publicarlo** |

**Cómo confirmar de qué anuncio es un calendario:** el multicalendar puede
mostrar **arriba un banner de OTRO anuncio** (ej. el aviso "Sal Gamma – Pronto
para publicar" que sale en todas las páginas de hosting). **Ese banner NO
indica qué calendario estás viendo.** Verificación fiable: `/hosting/listings`
→ clic en el nombre del anuncio → la **URL del editor** trae el ID
(`/hosting/listings/editor/<id>/details`).

### 3.2 Verificar / poner bloqueos y notas

- URL por **noches**: `/multicalendar/<listingId>/edit-selected-dates/<desde>/<última-noche>`
  (p. ej. `.../edit-selected-dates/2026-11-19/2026-11-20`).
- El panel lateral dice: **"Bloqueada por você"** o **"Disponível"** + botón
  **"Tem N observações"** + precio por noche.
- Clic en "Tem N observações" abre las notas en un diálogo con
  **Cancelar / Substituir** → **nunca clicar "Substituir"** (sobrescribe todas
  las notas de esas fechas). Clic en **Cancelar** para cerrar sin tocar nada.
- **Formato de nota (máx. 100 caracteres):**
  `Booking #1234567890 · Nombre Apellido · 3ad · 19-20 nov · $200.000`
- **El día de check-out queda libre** ("Disponível"), solo se bloquean las
  noches que duerme el huésped.
- Las noches "Indisponível · Conforme BookingFullBeta" con botón "Atualizar"
  son legado del iCal quitado → no aceptan notas, déjalas como están.

### 3.3 Errores ya cometidos en Airbnb (NO repetir)

- ❌ Confundir el **banner** de otro anuncio con el calendario que se está
  revisando (me pasó con Sal Gamma) → verificar ID como dice §3.1.
- ❌ Apretar **"Substituir"** en el diálogo de observaciones → perdería las
  notas ya puestas. Solo **Cancelar**.

---

## 4. Checklist anti-repetición (errores ya cometidos)

> Filas marcadas **[PW]** = errores de la herramienta **Playwright** (no aplican
> si operas desde **Claude in Chrome**, que hace clic directo sin inspeccionar
> elementos). Las demás aplican a cualquier forma de operar.

| # | Error cometido | Qué hacer ahora |
|---|---|---|
| 1 | Puse **URLs directas** al extranet de Booking | Cero URLs: menú + filtros en pantalla (§1.2) |
| 2 | Asumir "no hay reservas" con la tabla **todavía cargando** | Esperar el `loading` (3–4 s) y releer (§1.3) |
| 3 | **[PW]** `browser_take_screenshot` **sin `scale`** → error | Pasar siempre `scale: "css"` |
| 4 | **[PW]** `browser_find` con `regex` → error "Provide either text or regex" | Usar `text` o `browser_evaluate` |
| 5 | **[PW]** `browser_click` en filas de la app → **timeout** por animación | `row.click()` vía `browser_evaluate` (§2.3) |
| 6 | Tomar el **banner** de Airbnb por el listado del calendario | Verificar ID en `/hosting/listings` (§3.1) |
| 7 | Casi sobrescribo notas al clicar **"Substituir"** | Solo **Cancelar** en ese diálogo (§3.2) |
| 8 | Leer `.env` para credenciales → el usuario lo **rechazó** | Login solo con clics; nunca leer secretos (§0.4) |
| 9 | Peligro de clic en **"Borrar"** de la app | Nunca tocar Borrar/pagos sin orden (§2.3) |
| 10 | **[PW]** `alert`/`confirm` desde JS bloquean la extensión | No dispararlos; dialogs nativos de Playwright |
| 11 | **[PW]** El click en enlaces `target=_blank` de Booking **no abre pestaña** | Ir al `href` del propio enlace con `goto` (§1.5) |
| 12 | **[PW]** El calendario del datepicker **tapa** el botón "Mostrar reservas" | `Escape` antes de clicar el botón, con `{force:true}` (§1.5) |
| 13 | **[PW]** Casi toda la extranet da timeout **"not stable"** | Clicks con `{force:true}` o `el.click()` por JS (§1.5) |
| 14 | Asumir que **Escape cierra los modales** de la app Nova Inns | No lo cierra: clic en la **X** del modal (§5) |
| 15 | Clicar iconos de una fila **sin ver si están en pantalla** | Captura primero: si la fila está cortada, hacer scroll (§5) |

---

## 5. ¿Leer por captura (screenshot) o por HTML? (análisis de velocidad)

Comparativa medida en las pruebas del 17 nov 2026:

| Tarea | Por HTML/texto | Por screenshot |
|---|---|---|
| Leer las **28 reservas** de FullLife en Booking | **1 llamada** `evaluate` (~1 s), todo el texto | 1 captura + scroll + 2-3 capturas más (la tabla pasa el viewport) |
| Sacar el **perfil del huésped** | 1 llamada → modal como texto | 1 captura + leer imagen |
| Ver **qué pasa visualmente** (tapón del datepicker, modal abierto, fila cortada) | Adivinando con el DOM | **1 captura y lo ves todo** |
| Detectar que **Escape no cierra** el modal | Imposible saberlo sin probar | Captura → se ve que siguió abierto |

**Veredicto:**

- **Para analizar datos gana el HTML, y por mucho:** un `innerText`/`evaluate`
  trae decenas de filas en milisegundos; los textos son **baratos en tokens**
  y los valores exactos (precios, IDs de 10 dígitos) no se "leen mal" como en
  una imagen.
- **Para entender el estado visual gana el screenshot:** 1 imagen = layout
  completo de golpe (qué hay encima de qué, qué se ve cortado, si algo abrió
  de verdad).
- **Ojo:** no es "HTML vs screenshot", es **texto corto vs imagen grande**.
  El snapshot YAML de página completa también es lento (por eso se usa
  `browser_find`/`evaluate` = texto quirúrgico).

**Flujo híbrido recomendado (~80% texto, ~20% capturas):**

1. **Captura** (1-2 s) → entender dónde estoy y qué hay.
2. **Texto corto** (`browser_find` / `browser_evaluate`) → extraer datos y
   actuar con precisión.
3. **Captura final** → verificar que quedó como debe.

Las capturas se usan sobre todo para **diagnóstico** ("¿por qué no hace
click?") y **verificación**, nunca para extraer listas largas.

**Pruebas de validación (17 nov 2026, solo coordenadas + capturas, cero HTML):**

- Prueba 1: clic por coordenadas en la fila de Sharik → abrió su modal.
- Prueba 2: cargar app → filtrar **Diciembre** → abrir icono de **<Huésped A>**
  → cerrar con la **X**: **4/4 aciertos** (más un scroll porque la fila estaba
  cortada en pantalla).
- Aprendizajes: en la app los iconos de fila son Observaciones (burbuja) ·
  Editar (lápiz) · Pago (verde) · Borrar (papelera); la burbuja siempre en
  **x≈599**; **Escape no cierra el modal** (hay que clicar la X).

### 5.1 Aprendizajes de la prueba Liliana Astudillo

- Para acelerar la búsqueda en Booking: usar el filtro amplio de fechas,
  revisar las páginas de resultados y localizar el nombre en el texto de la
  tabla; después abrir el enlace generado por Booking.
- El perfil puede no mostrar teléfono. No inventarlo ni añadirlo a la app si
  Booking no lo revela.
- Distinguir siempre **precio total de Booking** y **precio base de la app**:
  Booking puede mostrar el total con IVA, mientras la app conserva la tarifa
  base.
- El chat puede estar vacío; registrar explícitamente “sin mensajes del
  huésped registrados” solo después de revisar la sección
  `#res-guest-messaging`.
- Si una herramienta devuelve texto con formato envolvente, no reutilizar la
  respuesta completa como URL: extraer únicamente el `href` válido.
- Mantener las expresiones regulares simples y probarlas en una evaluación
  pequeña antes de usarlas en un flujo largo.
- Después de editar observaciones, volver al detalle de la reserva y verificar
  visualmente el texto guardado.

### 5.2 Operación masiva por rango de fechas

- **Ignorar siempre las reservas canceladas** en operaciones de información:
  no abrir perfil, no leer chat y no intentar editarlas en la app. Solo
  procesar reservas activas/confirmadas (por ejemplo, estado `OK`). Esto evita
  perder tiempo y evita trabajar sobre reservas sin operación vigente.
- No asumir que todas las reservas pertenecen a FullLife: conservar el
  `hotel_id` de cada fila (FullLife `16179875`, Catedral `17532173`) al abrir
  el detalle de Booking.
- Para evitar duplicados, buscar primero `Perfil Booking` en Observaciones;
  si ya existe, no volver a anexar la información.
- En perfiles sin datos adicionales, registrar solo lo que realmente se
  observó. Un modal vacío no autoriza a inventar historial, teléfono o país.
- El chat debe revisarse por reserva. Si solo aparece el encabezado
  "Conversación con el cliente" sin mensajes, se puede registrar que no hay
  mensajes del huésped; si la sección no carga, dejar constancia de que no se
  pudo leer, sin confundirlo con chat vacío.
- Para una operación masiva rápida y segura: filtrar una sola vez por rango,
  obtener nombre + número + alojamiento, procesar cada reserva y verificar al
  final únicamente las filas editables que sí existen en la app.

### 5.3 Flujo completo Booking → Airbnb → Nova Inns

Aprendizajes de la prueba completa con <Huésped D>:

- No asumir que Airbnb quedó desbloqueado: comprobar primero el estado real
  de las fechas.
- En Airbnb, si la nota ya existe, solo verificarla; no duplicar comentarios.
- En Nova Inns, crear una reserva con fechas no basta: validar también
  **huéspedes, precio y plataforma**.
- Una reserva nueva puede quedar accidentalmente con `$0` y un solo huésped si
  no se revisan los campos antes de guardar. Corregirlo antes de continuar.
- Conservar exactamente los datos obtenidos de Booking y no inventar teléfono,
  país, historial ni mensajes.
- La verificación final debe cubrir los tres sistemas: Booking, Airbnb y
  Nova Inns.
- Regla de velocidad segura: avanzar rápido, pero detenerse en cada pantalla
  crítica para comprobar el resultado; no confiar solo en que el botón
  "Guardar" o "Crear" haya respondido.

### 5.4 Prueba sintética de reserva Booking en Catedral

Se probó el flujo completo con una reserva ficticia de una noche para
Catedral, incluyendo un comentario absurdo y una ocupación superior a la
capacidad normal. No se registran aquí nombres, importes ni identificadores;
el objetivo fue validar el proceso.

**Proceso que funcionó:**

1. En Nova Inns se abrió **Nueva reserva**, se eligió Catedral Alfa, se
   introdujeron las fechas, se seleccionó Booking y se guardó la observación.
2. En la pestaña **Huéspedes** se agregó el huésped principal y los
   acompañantes necesarios para que el total de personas quedara correcto.
3. En Airbnb se identificó el anuncio correcto desde **Anuncios** (no se
   asumió que el primer calendario abierto correspondía a Catedral). El
   calendario de Catedral se abrió con su `listing_id` y se bloqueó la fecha.
4. Al bloquear una fecha apareció **Añadir observación**. La nota privada de
   Airbnb tiene límite de 100 caracteres; se usó una versión breve del
   comentario y se guardó.
5. Se verificó la app: alojamiento, fechas, número de huéspedes, precio,
   plataforma, estado y observaciones.

**Errores y correcciones de la prueba:**

- La primera creación de una reserva podía quedar con precio `$0`; solución:
  abrir **Editar → Pagos**, introducir el precio base y monto recibido, y
  guardar de nuevo.
- Las fechas introducidas no actualizaron automáticamente el total; no se
  debe interpretar `$0` como precio válido sin revisar la pestaña Pagos.
- El calendario inicial de Airbnb era FullLife; se corrigió buscando el
  anuncio Catedral en **Anuncios** y usando su calendario propio.
- El comentario de Airbnb no se escribe en el bloqueo inicial: aparece
  después de bloquear mediante **Añadir observación**.
- Una reserva con muchos huéspedes requiere añadir acompañantes; comprobar el
  contador final antes de crear.
- Los comentarios largos pueden rechazarse por el límite de Airbnb; resumir
  sin perder la información operativa importante.

**Regla final para este flujo:** crear → revisar huéspedes → revisar Pagos →
verificar Airbnb → verificar nuevamente el detalle de Nova Inns. Al terminar,
eliminar capturas y artefactos de sesión.

**Corrección crítica para futuras altas:** no pulsar **Crear** en Nova Inns
hasta completar todas las pestañas del formulario. El orden correcto dentro
del formulario es **General → Huéspedes → Pagos → revisión final → Crear**.
La app conserva los datos mientras se cambia de pestaña, por lo que no hay
razón para crear primero y editar después. Si el encabezado todavía muestra
**Total $0** o el contador de huéspedes no es el esperado, la reserva aún no
está lista para guardarse.

### 5.5 Reservas de varias noches

- Diferenciar siempre las **fechas de la reserva** de las **noches que se
  bloquean**. Una reserva del 17 al 20 tiene check-in el 17, check-out el 20
  y ocupa las noches del **17, 18 y 19**; el día 20 debe quedar disponible.
- En Nova Inns se introducen directamente check-in `17` y check-out `20`.
- En Airbnb, después de confirmar el `listing_id` correcto, se puede abrir la
  selección del rango completo con `/edit-selected-dates/2026-11-17/2026-11-19`
  y bloquear las tres noches en una sola acción.
- La nota de Airbnb debe explicar claramente el rango de la reserva, pero el
  estado del calendario debe respetar la regla de noches: no bloquear el
  checkout.
- Para una reserva de varios días, verificar al final: alojamiento, check-in,
  checkout, número de noches, huéspedes, precio, plataforma, observaciones y
  que el día de salida figure como disponible en Airbnb.

### 5.7 Cerrar noches directamente en el calendario de Booking

Prueba con una reserva ficticia de Catedral del 14 al 18 de diciembre:

- En Booking, la reserva del 14 al 18 ocupa las noches **14, 15 y 16**; el
  día 17 es el checkout y no se cierra.
- Ruta segura: entrar por el alojamiento desde el home → **Calendario y
  precios** → **Calendario**, sin construir una URL del extranet.
- El panel puede abrirse con una fecha vieja ya seleccionada. Hay que
  desmarcarla antes de escoger el nuevo rango; de lo contrario el periodo
  aplicado queda equivocado.
- Para cambiar de mes, abrir el selector de fechas del panel y usar **Mes
  siguiente** hasta diciembre. Seleccionar el día 14 y luego el 16: el panel
  debe mostrar **3 fechas seleccionadas** y el periodo `14–16 de diciembre`.
- En **Abrir o cerrar reservas**, marcar **Cerrado** (la opción superior del
  panel, no solo el cierre de una tarifa) y pulsar **Guardar**.
- No basta con que el radio cambie: esperar la confirmación visible
  **“Los cambios se han guardado correctamente”**.
- Error cometido en esta prueba: intentar rellenar las fechas del panel como
  texto no cambió realmente la selección; los campos tienen una máscara de
  fecha. Solución: usar el selector visual de fechas y verificar el contador y
  el periodo antes de guardar.

**Errores adicionales al volver a abrir el rango:**

- No reutilizar `ref` de una pestaña o snapshot anterior: al cambiar de pestaña
  o recargar Booking, las referencias quedan obsoletas.
- Una limpieza de sesión puede dejar activa otra pestaña; comprobar siempre
  que la pestaña actual sea el calendario del alojamiento correcto antes de
  continuar.
- Si el datepicker sigue visible, bloquea los radios **Abierto/Cerrado**;
  cerrarlo primero haciendo clic de nuevo en el campo de fecha o con la acción
  visual correspondiente.
- Para revertir un cierre: seleccionar visualmente el rango completo,
  comprobar que el panel diga `14–17 de diciembre`, cerrar el datepicker,
  marcar **Abierto**, pulsar **Guardar** y esperar el mensaje de confirmación.
- La verificación final no es opcional: comprobar que Booking muestre
  **“Los cambios se han guardado correctamente”** antes de terminar.

### 5.6 Errores de construcción de scripts Playwright

- `SyntaxError: Unterminated template` significa que el JavaScript enviado a
  `execute` quedó abierto: normalmente hay backticks, comillas o saltos de
  línea sin escapar dentro de otro template literal.
- `SyntaxError: Invalid or unexpected token` suele tener el mismo origen en
  scripts largos con textos, acentos, comillas o caracteres especiales. Es un
  error del script, no de la aplicación ni de los datos.
- Estos errores ocurren **antes** de que Playwright ejecute una acción; no
  deben interpretarse como una operación parcialmente realizada.
- Para no repetirlos: dividir los flujos largos en llamadas pequeñas, usar
  `browser_fill_form` para campos, evitar templates anidados, y pasar textos
  largos mediante `JSON.stringify` o variables seguras.
- Después de cualquier error de sintaxis, comprobar el estado real de la
  pantalla antes de reintentar: nunca asumir que una parte del flujo sí se
  ejecutó.

### 5.8 Aprendizajes Claude in Chrome (27 nov 2026)

- **Cerrar noches en el calendario de Booking (vista mensual):** clic en el primer día (queda seleccionado con dos "asas" ‖ a los lados) → **arrastrar el asa** hasta el último día de la estancia. Shift+clic NO extiende el rango. Verificar "N fechas seleccionadas" + Desde/Hasta en el panel → **Cerrado** → Guardar → esperar "Los cambios se han guardado correctamente".
- **Pestañas:** al abrir un alojamiento desde el home del grupo, Booking abre una pestaña nueva. **No cierres la pestaña de origen** hasta terminar: si la cierras, el grupo de pestañas de la extensión se pierde y la nueva queda fuera de control.
- **App Nova Inns — "Crear":** después de Crear, comprobar en la lista del mes que la reserva aparece. Una vez no se guardó (sin error visible); repetir el formulario lo resolvió.
- **Reservas que llegan durante/después de la revisión:** mirar también "Últimas reservas" en el home del alojamiento en Booking y la pestaña Próximos de Airbnb antes de dar por cerrada la revisión.
- **Precio Airbnb para la app:** "Ganhos" → "Você recebe" (ya descontada la comisión y los ajustes de precio).

### 5.9 Horarios y normas unificados (28 nov 2026)
- Checkout: Booking "Salida de 12:00 a 13:00" (ambos aptos); Airbnb checkout 12:00 (ambos; Airbnb solo admite una hora).
- Horario de silencio 22:00–07:00 en ambos aptos y ambas plataformas.
- Rutas: Booking → Establecimiento → Condiciones del alojamiento (Información del cliente / Normas de la casa → Editar). Airbnb → editor anuncio → Guia de chegada → Horários de check-in e checkout (`/arrival/check-in-out`); silencio en `/details/house-rules/quiet-hours`.
- Check-in aún distinto: FullLife Booking 11–21 vs Airbnb 14–23; Catedral Booking 14–23 vs Airbnb desde 15:00.

### 5.10 Hora de llegada de Booking (29 nov 2026)
- La "Hora aproximada de llegada" del detalle de Booking puede venir corrida 12 h (mostró 09:00–10:00 y era 21:00–22:00). Contrastar con la hora en que llegó la reserva; si no cuadra, registrar la hora corregida y avisar al usuario.
