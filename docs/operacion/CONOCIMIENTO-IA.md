# Conocimiento acumulado de la IA (memoria de Claude, exportada)

Es la memoria que Claude fue guardando mientras operaba Nova Inns, exportada el 2 dic 2026. Sirve para que cualquier IA o persona retome el trabajo desde otro computador.

Los manuales detallados están al lado:
- `PLAYBOOK-RESERVAS.md`: reservas Booking ↔ Airbnb ↔ app.
- `INTERACCION-APPS.md`: trucos de cada web.
- `LANZAR-APARTAMENTO.md`: abrir un apartamento nuevo, catálogo de WhatsApp, Google Business.

---

## 1. Visión y marca

- **Meta del dueño:** que Nova Inns sea **la referencia de alojamiento en Zipaquirá**, una marca "nivel McDonald's".
- **Nova Inns es la marca principal.** Cada apartamento es "Apartamento <palabra de Zipaquirá> <letra griega>":

| # | Nombre | Estado |
|---|---|---|
| 1 | Apartamento Catedral Alfa | operando |
| 2 | Apartamento FullLife Beta | operando |
| 3 | Apartamento Sal Gamma | lanzamiento ~dic 2026 (existe en la app; en Airbnb "Pronto para publicar") |
| 4 | Apartamento **Mina Delta** | apertura feb 2027 |
| 5–6 | ideas: Muisca Épsilon (temático), Zipa Zeta (premium) | — |

- **Roadmap feb 2027:** página web propia (reservas directas) y publicidad con Ads (Google Business ofrece USD 350 de crédito a anunciantes nuevos).
- **Estrategia:**
  - Más reservas directas (WhatsApp, Google, web), porque ahorran la comisión de Booking o Airbnb (~15–18 %).
  - Juntar reseñas de Google.
  - Mantener marca y procesos iguales en todos los apartamentos.

## 2. IDs y datos clave

| | Catedral Alfa | FullLife Beta |
|---|---|---|
| Booking hotel_id | 17532173 | 16179875 |
| Airbnb listingId | 1799712731279041219 | 1667621717535964747 |
| Google Business id | 6418164528928472222 | 3169095899824148266 |
| Link de reseña Google | g.page/r/CV_uS-2zO6aDEAE/review | g.page/r/CWbNiXFStwLFEAE/review |
| Dirección | Calle 15 #10-47, Zipaquirá | Calle 14 #10-08, La Esmeralda, Zipaquirá |
| Capacidad | 12 huésp · 3 hab · 6 camas · 2 baños | 5 huésp · 2 hab · 3 camas · 1 baño |

- **Grupo de Booking:** hotel_account 24953051.
- **App de producción:** https://reservation.nova-inns.pro/. API: https://reservationapi.nova-inns.pro/api/…
- **Teléfono y WhatsApp Business:** 301 512 7450 (`wa.me/573015127450`).

## 3. Reglas de oro (las puso el dueño)

1. **Nunca escribir contraseñas** ni usar el autocompletar de Chrome. Si un sitio pide login: pausar, avisar ("inicia sesión y me dices listo") y seguir con lo demás.
2. **Nunca leer `.env` ni credenciales.**
3. **No tocar la base de datos de Mongo:** nada de migraciones ni escrituras. Los bugs se arreglan en el código. Leer está bien.
4. **Booking: nada de links directos profundos, porque tumban la sesión.** Se navega con clics desde el inicio del grupo y el menú, como un humano.
5. **Mandar mensajes** (WhatsApp, correo) solo con el OK del dueño sobre el texto exacto.
6. **Borrar o cancelar:** las reservas canceladas o no-show las borra el dueño. Nunca hacer clic en "Borrar" de la app ni en "Substituir" de las notas de Airbnb.
7. **No sugerir pedir tarjeta de crédito en Booking.** Ya le dio problemas.
8. **Publicar en Airbnb** (Sal Gamma) solo con orden explícita.
9. **Deploy:** solo con commit de release + tag `vX.Y.Z`, cuando el dueño lo apruebe.
10. **Cuando el dueño dice "analiza":** primero reportar y proponer, después editar.
11. El dueño prefiere **pocas preguntas y acción directa**. Confirmar solo lo raro: choques de fechas, precios que no cuadran, cosas irreversibles.

## 4. Operación de reservas (resumen)

- **No hay sincronización automática entre Booking y Airbnb.** Los iCal se quitaron el 15 nov 2026. La IA hace la sincronización a mano en los dos sentidos.
- **Reserva de Booking:**
  - Buscarla en Reservas con filtro de check-in **desde hoy hasta hoy + 2 meses, siempre ese rango**.
  - Precio en la app = "Importe sujeto a comisión" (sin IVA, sin restar comisión). Recibido 0, o sea "Falta pago".
  - Acompañantes vacíos: total de personas − 1.
  - Observaciones completas: n.º de reserva, fecha en que llegó, adultos y niños, desglose de precio, política, perfil del huésped, chat.
  - Bloquear esas noches en Airbnb con nota: `Booking #n · Nombre · 3ad · 29-30nov · $precio` (máx. 100 caracteres).
- **Reserva de Airbnb:** primero revisar que no choque en Booking. Después cerrar esas noches en Booking (Calendario → arrastrar el rango → Cerrado → Guardar → "Los cambios se han guardado correctamente").
- **Reserva directa:** crearla en la app con plataforma Directo. Cerrar Booking y Airbnb. Después de crear, revisar que no haya un duplicado (ya pasó que otra sesión o NovaAI creó la misma reserva).
- **Hora de llegada de Booking:** puede venir corrida 12 h (09:00 que en realidad era 21:00). Contrastar con la hora en que llegó la reserva.
- **Política:** reservas con máximo 1 mes de anticipación. Las de mucho antes cancelan más. En Booking FullLife, las fechas sin precio se vendían a 132k con "Fully flexible"; por eso se cerraron desde el 13 ene 2027.
- **Horario:** check-in desde las **3:00 pm**, check-out **11:00 am** (Airbnb).
- **Mensaje de bienvenida (día antes):** corto y cálido: saludo de Nova Inns + nombre del apto, fechas, check-in 3 pm, dirección y WhatsApp 301 512 7450. **No** pedir hora de llegada ni cédula en ese mensaje (al dueño le parece acosador). En Airbnb el chat es el `div#message_input` (contenteditable); la `textarea` de la derecha es la nota privada de 100 caracteres, no confundirlas.
- **IVA en Booking:** el dueño **no es responsable de IVA**. Catedral y FullLife tenían "IVA 19 % no incluido" (para clientes en Colombia), así que en la búsqueda salía "+19 % impuestos" y la competencia se veía más barata. Ese dato **no se edita** en Establecimiento → IVA/tasas/cargos (solo se ve). Se pide a Booking por Bandeja de entrada → Mensajes de Booking.com → Ver opciones de contacto → Info general → IVA → Enviar mensaje. Solicitud enviada el 4 dic 2026 (responden en ~2 días). **Sal Gamma y los siguientes: sin IVA desde el alta.**
- **Precio por persona en Booking:** 3–4 personas sin descuento, 2 personas −10 %, 1 persona −15 %.

## 5. Cédulas (flujo que el dueño aprobó)

1. Las fotos llegan a `~/Downloads`.
2. Enderezar y recortar cada cara con ffmpeg (`perspective=x0:y0:x1:y1:x2:y2:x3:y3,scale=1200:757`) y guardarla como PNG en Descargas.
3. Mejorar en **ChatGPT**, en **un solo chat para las dos caras**: primero el frente con el prompt, se espera la imagen, y en el mismo chat se adjunta el reverso con el mismo prompt. Prompt exacto: "Mejora la calidad de este documento, mejora la iluminación, no inventes data, y USA tu modelo de imágenes."
4. Descargar el resultado y **comparar cada dato** con la original. GPT llegó a cambiar la línea pequeña de abajo del reverso.
5. Subir frente y reverso a la reserva. Llenar nombre completo, CC sin puntos, fecha de nacimiento y País/Depto/Ciudad (lugar de nacimiento del reverso).
6. Mandar los archivos a la Papelera cuando el dueño diga.

Muchas veces solo llega la cédula de quien reserva. Es normal.

## 6. WhatsApp Business y Google Business

Todo el detalle está en `LANZAR-APARTAMENTO.md` §5–6. Lo más importante:

- **WhatsApp web:**
  - Catálogo con un ítem por apartamento: 10 fotos, precio "desde", link de Airbnb, País de origem = Colômbia.
  - La bienvenida y la ausencia solo se configuran desde el celular.
- **Google:**
  - Fotos, portada y logo se suben en `google.com/local/business/<ID>/promote/photos/{add,cover,logo}`.
  - El link de reseña sale de `.../promote/reviewsolicitation`.
  - Las fichas de alojamiento no tienen campo de descripción.
  - El **pin del mapa** es un dato aparte de la dirección: que lo ajuste el dueño.

## 6b. Fotos

- Sin fotógrafo: celular del dueño + IA (Claude con ffmpeg y PhotoCraft, más ChatGPT).
- **Renovación de fotos de todos los apartamentos: semana del 7–13 dic 2026.**
- Guía completa en `LANZAR-APARTAMENTO.md` §10: 20–30 fotos, 5 primeras fuertes, mejorar sin inventar.

## 7. Desarrollo (frontNovaInns / backNovaInns)

- **Deploy automático con tag.** Flujo:
  1. Commit del cambio.
  2. `git pull --rebase`.
  3. `npm version patch --no-git-tag-version` + `node scripts/gen-version.mjs`.
  4. `git add package.json public/assets/version.json`.
  5. Commit `chore: release X.Y.Z`.
  6. `git tag vX.Y.Z`.
  7. Push de main y del tag.
- Si el cambio toca front y back, se hace release en los dos. Versión del front: `https://reservation.nova-inns.pro/assets/version.json`.
- **`Booking.apartmentId` se guarda como string** (Mongoose 9 lo resuelve como Mixed). En los aggregate se filtra como string, nunca con `new Types.ObjectId`.
- **Calendario:** `findForCalendar` selecciona solo algunos campos. Si el front necesita otro campo (ej. `billing.platform`), hay que agregarlo al select del back.
- Componente reutilizable `platform-icon` (logos de Booking, Airbnb y Directo).

## 8. Automatización del navegador (Claude in Chrome)

- Trabajar en el Chrome real del dueño, en una pestaña propia. El grupo de pestañas se pierde entre turnos: `navigate` sin tabId crea uno nuevo.
- **Subir archivos:**
  - Copiarlos antes al scratchpad.
  - Hacer visibles los `input[type=file]` con JS (`aria-label`) y buscarlos con `find`.
  - Máximo ~10 MB por llamada.
- **Formularios de la app:**
  - Verificar con JS lo que se escribió.
  - Fechas con `form_input` "YYYY-MM-DD".
  - Textarea con el setter nativo + eventos `input`/`blur`.
  - Recargar y verificar después de guardar.
- **Fotos de Airbnb:** `a0.muscache.com/im/pictures/hosting/Hosting-<id>/original/<uuid>?im_w=1440`.
- **Iframes de Google** (editor de fotos): abrir la URL `google.com/local/business/<ID>/...` directo en la pestaña.
