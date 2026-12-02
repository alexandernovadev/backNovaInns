# PLAYBOOK: operación de reservas Nova Inns (Booking ↔ Airbnb ↔ app)

> Manual de traspaso para que **cualquier IA o persona** pueda operar las reservas igual que Claude.
> Fuente: la memoria de trabajo de Claude y la experiencia de las sesiones del 14–16 nov 2026.
> Última actualización: 17 nov 2026.

---

## 1. Qué es y quién manda

- **Nova Inns:** apartamentos turísticos del usuario (Alexander Nova) en Colombia, vendidos por **Booking.com** y **Airbnb**. Todas las reservas se registran en la **app propia**: https://reservation.nova-inns.pro/
- **El operador** (antes Claude, ahora quien lea esto) se encarga de la **sincronización manual** entre Booking, Airbnb y la app. El calendario iCal nativo entre Booking y Airbnb **se quitó a pedido del usuario el 15 nov 2026**: falló y causó una doble reserva. **No hay sincronización automática.** Todo se verifica a mano.
- El usuario suele escribir **desde el celular** (Claude mobile con Remote Control, `/rc NovaInns Reservas`). La ventana de Claude Code vive en un PC encendido 24 h. Para recuperarla: `claude --continue` y luego `/rc`.
- Toma la iniciativa: cuando el usuario menciona reservas, Booking o Airbnb, corre el flujo completo sin que te guíe paso a paso. **Confirma solo lo inusual**: choques de fechas, precios que no cuadran o reservas raras.

## 2. Propiedades e IDs

| Propiedad | Booking hotel_id | Booking room_id | Airbnb listingId | Notas |
|---|---|---|---|---|
| **Catedral Alfa** | 17532173 | (ver calendario) | 1799712731279041219 | Ocupación estándar 4, máx 12; recargos desde la 5.ª persona |
| **FullLife Beta** | 16179875 | 1617987501 | 1667621717535964747 | Ocupación estándar 5, máx 6; +45.000 por la 6.ª persona |
| **Sal Gamma** | — | — | (listing "Pronto para publicar") | Existe en la app; en Airbnb **no está publicado**. **No publicarlo** sin orden del usuario |


> **Lanzar un apartamento nuevo (Sal Gamma) / WhatsApp catálogo / Google Business:** ver `LANZAR-APARTAMENTO.md`.

## 3. Reglas de oro

1. **Nunca metas contraseñas**, ni con autocompletar de Chrome. Si Booking o Airbnb pide login: pausa esa parte, avisa al usuario ("inicia sesión y me dices listo") y sigue con lo que no necesite ese sitio.
2. **Nunca toques la base de datos** (Mongo) a mano: nada de migraciones ni escrituras. Todo cambio de datos se hace **por la app**. Las consultas de solo lectura sí se pueden.
3. **Antes de cerrar o abrir fechas, revisa choques** en la otra plataforma.
4. **Bloquea en las dos direcciones:** reserva de Booking → bloquear en Airbnb; reserva de Airbnb → cerrar en Booking.
5. **No sugieras exigir tarjeta de crédito en Booking**: el usuario lo probó y le dañó otras reservas.
6. **Las reservas canceladas o no-show las borra el usuario** de la app; tú no.
7. Cuando el usuario diga que abre una noche "a ver si cae alguien", **confirma CUÁL apartamento**. Por un apartamento equivocado pasó el incidente <Huésped C>/<Huésped B> (§10).
8. **Política de anticipación:** desde el 15 nov 2026 Booking acepta reservas con **máximo 1 mes** de anticipación. Las viejas con meses de anticipación son legado; si algo no cuadra, márcalo con "OJO" en observaciones.

## 4. Flujo A: reserva nueva de **Booking** → app → Airbnb

### A1. Encontrarla en el extranet de Booking
- **Entra primero a https://admin.booking.com (home)** y navega por el menú. Si pegas una URL profunda de entrada, Booking suele pedir login otra vez.
- Menú **Reservas**, con filtro por **Check-in** desde **hoy hasta hoy + 2 meses. SIEMPRE ese rango**, también para buscar "la reserva que acaba de llegar". **Nunca** uses un rango de 1–2 días (ni por "Fecha de reserva"): no se ve nada y no se entiende el panorama. Con la lista completa, compárala con la app para encontrar la nueva. URL útil una vez dentro: `.../extranet_ng/manage/search_reservations.html?hotel_id=<ID>&lang=es&date_from=AAAA-MM-DD&date_to=AAAA-MM-DD&date_type=arrival`, luego "Mostrar".
- "Llegó ayer" significa que la reserva se **recibió** ayer (ver "Fecha de reserva"), no que el huésped hizo check-in.
- Al hacer click en el número de reserva o en el huésped se abre el detalle en una pestaña nueva.

### A2. Sacar los datos del detalle
- **Precio para la app = "Importe sujeto a comisión"**, el subtotal sin IVA (ej. COP 1.942.750). Es lo que gana el usuario. **NO restes la comisión ni uses el total con IVA.**
- Adultos y niños (con edades), noches, fechas, desglose (subtotal, IVA, comisión, tarifa por noche), política de cancelación y prepago.
- **Perfil del huésped:** click en el nombre para ver su historial en Booking (nuevo o con N estancias, país, idioma, si aceptó las normas).
- **Lee el chat** con el huésped. Si queda algo pendiente (ej. que confirme una fecha), agrégalo como línea "OJO" en observaciones.
- ⚠️ Si la tarifa sale **~132.000/noche "Fully flexible"** en FullLife, **avísale al usuario**: es la fuga de §7.

### A3. Revisar que no choque
- Revisa en la app y en Airbnb que esas noches estén libres en ese apartamento. Si hay choque, **para y avisa al usuario.**

### A4. Registrar en la app
- `https://reservation.nova-inns.pro/bookings/new` (formulario `pages/bookings/booking-form`).
- Campos:
  - **Apartamento**: el que corresponda.
  - **Check-in / Check-out**.
  - **Plataforma**: `Booking`.
  - **Huésped principal**: nombre completo.
  - **Acompañantes**: la app cuenta huéspedes como principal + acompañantes, así que agrega **(total de personas − 1) acompañantes vacíos**.
  - **Precio base**: el "sujeto a comisión". La app lo **redondea hacia abajo a múltiplos de 100** al salir del campo; es intencional.
  - **Monto recibido: 0**, para que quede en **FALTA PAGO**.
  - **Método de pago**: el que viene por defecto.
  - **Observaciones** (pon todo lo posible; la nota sirve después):
    ```
    Reserva Booking #<n.º reserva> · Recibida el 14 nov 2026.
    5 adultos + 2 niños (8 y 12 años) · 5 noches (28 dic – 2 ene).
    Booking: subtotal $1.942.750 + IVA $X · comisión $Y · tarifa/noche $Z.
    Cancelación: gratis hasta ... / sin prepago.
    Huésped: nuevo en Booking / N estancias · país · idioma · aceptó normas.
    OJO: <algo pendiente del chat>
    ```
- Truco de URL de la lista: `bookings?year=2027&month=0`. **El mes va de 0 a 11** (0 = enero).

### A5. Bloquear en Airbnb y dejar nota
- Revisa que las noches estén **bloqueadas** en el calendario Airbnb del mismo apartamento. **El día de check-out queda libre.**
- Para bloquear o agregar nota: `https://pt.airbnb.com/multicalendar/<listingId>/edit-selected-dates/<desde>/<última-noche>` → bloquear si hace falta → **"Adicionar observação"**.
- **Nota máximo 100 caracteres**, con este formato:
  `Booking #<n.º reserva> · <Huésped A> · 5ad+2niños · 28dic-2ene · $1.942.750`
- Si la noche ya tiene una nota corta (solo el nombre), **reemplázala** por el formato completo.
- Las noches "Indisponível · Conforme BookingFullBeta" con solo el botón "Atualizar" venían del iCal viejo, que ya se quitó. Si todavía aparece alguna, no acepta notas; déjala como está.
- La interfaz de Airbnb está en **portugués** (pt.airbnb.com), porque así la tiene configurada el usuario.

### A6. Reportar
Una línea al usuario: qué reserva, qué apartamento, fechas, precio, que quedó en la app y bloqueada en Airbnb.

## 5. Flujo B: reserva nueva de **Airbnb** → app → Booking

1. Busca en Airbnb (Hoy / Reservas en `pt.airbnb.com/hosting`) el código (ej. <código Airbnb>), el huésped, las fechas y el pago al anfitrión.
2. **Revisa las mismas noches en Booking**: si hay una reserva de Booking encima es un **choque**; avisa ya.
3. Regístrala en la app con **Plataforma `AirBnB`** y observaciones con código, personas, noches y precio.
4. **Cierra esas noches en el calendario de Booking** del mismo apartamento: Calendario y precios, vista mensual, por ejemplo `.../manage/calendar/index.html?hotel_id=16179875&view_mode=MONTHLY&room_id=1617987501&from=AAAA-MM-01`. Sin este paso se repite la doble reserva.

## 6. Flujo C: rutina diaria y otras tareas

- **Revisión general**, por apartamento: lista las reservas activas (OK) de Booking → compara con la app mes a mes → crea las que falten → verifica los bloqueos y notas en Airbnb.
- **Airbnb:** revisa **llegadas y salidas de hoy**.
- **Reseñas de huéspedes en Airbnb** (`pt.airbnb.com/hosting/reviews/<id>/edit`), solo cuando el usuario lo pida: **5★ en todas las categorías**, texto cálido y positivo. Si te pasa un texto, úsalo.
- Responder reclamaciones (ej. <Huésped B>) es opcional y se hace solo si el usuario lo pide.
- **Llenar huéspedes con fotos de cédulas** (al check-in): las fotos suelen llegar a `~/Downloads`, a veces con varias cédulas en una sola imagen (frentes juntos, reversos juntos). Recorta cada lado por separado con `sips --cropOffset <y> <x> -c <alto> <ancho>` en el scratchpad y revisa el recorte. En la app: Editar → pestaña Huéspedes → nombre completo como sale en la cédula (nombres + apellidos), N° de ID sin puntos, fecha de nacimiento, País/Depto/Ciudad (autocompletado: escribe y elige la opción; si no hay otro dato, usa el lugar de nacimiento del reverso) y sube Frontal/Trasera con `file_upload` al input de archivo. Si llegan menos cédulas que personas, deja vacíos los acompañantes que faltan y avísale al usuario. Guarda. (Ej.: <Huésped D>, 19 nov 2026.)

## 7. Precios y configuración de Booking (estado al 15–16 nov 2026)

- **Precio por persona** (todas las tarifas, en ambas propiedades):
  - 3–4 personas: sin descuento. Se guardó como **−COP 1**, porque Booking no acepta 0% y se evitó el toggle Off.
  - 2 personas: **−10%**.
  - 1 persona: **−15%**.
  - Configuración en `.../manage/occupancy-pricing/setup.html?hotel_id=<ID>`.
- **Fuga detectada en FullLife:**
  - Las fechas sin precio en la Standard Rate (COP 0) se seguían vendiendo por la tarifa "Fully flexible" a **132.000 fijos** (−10%, probablemente Genius). Así reservaron barato y con mucha anticipación Saravia, Cees-Jan y Francelee.
  - **Arreglo aplicado:** FullLife en Booking quedó **cerrado desde el 13 ene 2027, sin fecha de fin**. Diciembre y hasta el 12 ene tienen sus precios reales (211–230k).
  - **Cuando se acerquen esas fechas** o el usuario ponga precio a un mes nuevo, **reabre en Booking**, revisando antes que la Standard Rate tenga precio.
  - La opción "Mostrar disponibilidad hasta 30 días" **no cierra fechas ya abiertas.**
- **Catedral:** bien. Precio 289k; la disponibilidad termina sola después del 12 feb 2027.
- Booking tiene las condiciones **no reembolsable / prepago desactivadas** ("desactivado temporalmente"), así que toda reserva nueva tiene **cancelación gratis.**
- **Genius:** inactivo en las dos. FullLife es elegible; Catedral todavía no (solo tiene 1 reseña).
- **Sincronización de calendarios (quitada):**
  - Booking: Calendario y precios → Sincronizar calendarios (`.../manage/sync/index.html?hotel_id=<ID>`). Se quitó "AirbnbFullBeta".
  - Airbnb: `multicalendar/<id>/availability-settings` → "Conectar calendários". Se desconectó "BookingFullBeta".
  - Catedral nunca tuvo sincronización.

## 8. Trucos técnicos (Claude in Chrome / automatización)

- **Antes de tocar cualquier app, lee `INTERACCION-APPS.md`** (raíz de este repo): cómo interactuar con Booking, la app y Airbnb, **con la lista de errores ya cometidos para no repetirlos.**

- Trabaja en el **Chrome real del usuario** (extensión Claude in Chrome, o Playwright en modo extensión; ver `~/Documents/nova/job-applications/navegador-booking.md`). Ahí ya están las sesiones abiertas.
- **Anti-baneo Booking (17 nov 2026):** interactúa **como humano — clic, clic, clic**. Login solo con los botones azules precargados (nunca escribas la contraseña) y **cero URLs directas al extranet**: navega por el menú y usa los filtros de cada página. Todo el detalle en `navegador-booking.md` §2–§3.
- Mientras el agente maneja el navegador, el usuario no debe usar esa misma pestaña.
- **Booking:** entra siempre por el home (`admin.booking.com`) y luego al menú. Los links con `ses=...` caducan.
- **Formularios Angular de la app:** si escribir con el teclado simulado se come letras, usa el setter nativo más eventos `input`/`blur`. Los campos de precio formatean al hacer blur.
- **Airbnb multicalendar:** la URL `edit-selected-dates/<desde>/<hasta>` abre directo el panel de esas fechas; el rango es por noches.
- **No dispares `alert` ni `confirm`** desde JS: bloquean la extensión.
- Lee el chat del huésped en el detalle de Booking antes de registrar.

## 9. Desarrollo de la app (si hay que tocar código)

- **Repos:** `frontNovaInns` (Angular) y `backNovaInns` (NestJS + Mongo), ambos en rama `main`.
- **Deploy = tag.** Hacer push de un tag `vX.Y.Z` despliega solo. Flujo de release, por cada repo tocado:
  1. Commit del cambio.
  2. `npm version patch --no-git-tag-version` + `node scripts/gen-version.mjs`, luego commit `chore: release X.Y.Z` (package.json + public/assets/version.json).
  3. `git tag vX.Y.Z` y push de main y del tag.
- **Booking.apartmentId se guarda como string** (en Mongoose 9, `@Prop({type: Types.ObjectId})` resuelve a Mixed). Los `find()` funcionan; en los **aggregate, filtra apartmentId como string**, no como `new Types.ObjectId`. Los gastos (expenses) sí guardan ObjectId real.
- Si los datos se ven "mal", **arregla el código**, nunca migres la DB. Cuando el usuario diga "analiza primero", reporta antes de editar.
- **Modelo de reserva (front):**
  - `apartmentId`.
  - `group: { host: {fullName, idNumber?, birthDate?, location?, identifications[]}, members: [] }`.
  - `stay: { checkIn, checkOut, status: PENDIENTE|CHECK-IN|CHECK-OUT }`.
  - `billing: { basePrice, extraServices[{type: PARKING|LAUNDRY|OTHER, ...}], totalAmount, amountReceived, platform: Booking|AirBnB|Directo, paymentMethod: Efectivo|Nequi|Bancolombia|None, status: PAGADO|FALTA PAGO }`.
  - `observations`.
- **Rutas de la app:** `/bookings`, `/bookings/new`, `/bookings/:id`, `/bookings/:id/edit`, `/apartments`, `/calendar`, `/analytics`, `/tracker`, `/expenses`, `/nova-ai`, `/admin/*`.

## 10. Historial e incidentes para aprender

- **15 nov 2026, Catedral:** <Huésped C> (Airbnb <código Airbnb>, 15–16 nov) reservó una noche que también era de Booking #<n.º reserva> (<Huésped B>). El bloqueo en Airbnb que se había puesto para <Huésped B> apareció abierto; la causa no se sabe, quizá el usuario abrió el apartamento equivocado. <Huésped B> canceló gratis a las 17:43 y dejó una reclamación ("nadie contestaba a las 5:18 pm").
  - **Lección:** antes de aceptar o registrar cualquier reserva nueva, revisa la otra plataforma, y confirma el apartamento cuando el usuario abra noches.
- **Patricia Torres (15 nov):** reservó con mucha anticipación, sin tarjeta, y no respondió. Las reservas lejanas tienen alta tasa de cancelación y no-show, y al usuario no le gustan.
- **<Huésped A> (#<n.º reserva>, 28 dic – 2 ene, Catedral):** fue el primer registro con el formato completo de observaciones y nota (ver ejemplos arriba).

## 11. Checklist rápido

**Nueva reserva de Booking:**
- [ ] Encontrada en el extranet, con filtro de check-in hasta +2 meses.
- [ ] Precio = sujeto a comisión.
- [ ] Revisado el chat y el perfil del huésped.
- [ ] Sin choque en la app ni en Airbnb.
- [ ] Creada en la app: Booking, recibido 0, acompañantes vacíos, observaciones completas.
- [ ] Noches bloqueadas en Airbnb, con nota de ≤100 caracteres.
- [ ] Reporte de una línea al usuario.

**Nueva reserva de Airbnb:**
- [ ] Datos tomados de Airbnb.
- [ ] Sin choque en Booking.
- [ ] Creada en la app con AirBnB.
- [ ] **Noches cerradas en Booking.**
- [ ] Reporte al usuario.
