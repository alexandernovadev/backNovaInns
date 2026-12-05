# LANZAR UN APARTAMENTO NUEVO (Nova Inns)

Manual para poner en marcha un apartamento nuevo en todas las plataformas. Se escribió el 2 dic 2026, antes de lanzar **Apartamento Sal Gamma**. Recoge lo aprendido con Catedral Alfa y FullLife Beta.

Documentos relacionados: `PLAYBOOK-RESERVAS.md` (operación diaria de reservas) e `INTERACCION-APPS.md` (trucos de cada web).

---

## 0. Estado actual de los apartamentos

| | Catedral Alfa | FullLife Beta | **Sal Gamma (nuevo)** |
|---|---|---|---|
| App (reservation.nova-inns.pro) | ✅ | ✅ | ✅ ya existe en la app |
| Airbnb listingId | 1799712731279041219 | 1667621717535964747 | existe, **"Pronto para publicar"**: NO publicar sin orden |
| Booking hotel_id | 17532173 | 16179875 | ❌ falta crearlo |
| Google Business (id interno) | 6418164528928472222 | 3169095899824148266 (antes "Nova Inns") | ❌ falta crearlo |
| Link de reseña Google | https://g.page/r/CV_uS-2zO6aDEAE/review | https://g.page/r/CWbNiXFStwLFEAE/review | — |
| WhatsApp Business (catálogo) | ✅ ítem "Apartamento Catedral Alfa" ($290.000) | ✅ ítem "Apartamento FullLife Beta" ($220.000) | ❌ falta |
| Dirección | Calle 15 #10-47, Zipaquirá | Calle 14 #10-08, La Esmeralda, Zipaquirá | ? |
| Capacidad | 12 huésp · 3 hab · 6 camas · 2 baños | 5 huésp · 2 hab · 3 camas · 1 baño | ? |

- **Teléfono y WhatsApp:** 301 512 7450, `https://wa.me/573015127450`. Confirmar con el usuario que es el número del WhatsApp Business.
- **Marca:** **Nova Inns es la marca principal** de todos los apartamentos (logo, perfil de WhatsApp Business, títulos de Airbnb "… NovaInns"). Cada apartamento es un producto bajo esa marca.
- **Nombres decididos:** Catedral Alfa, FullLife Beta, Sal Gamma (dic 2026), **Mina Delta** (4.º, feb 2027). Ideas reservadas: Muisca Épsilon (5.º, temático), Zipa Zeta (6.º/premium). Patrón: palabra de Zipaquirá + letra griega en orden.
- **Nombre:** siempre **"Apartamento <Nombre> <Letra griega>"**, igual en todas las plataformas. Google lo exige así, sin palabras de relleno.

---

## 1. Datos que hay que pedirle al usuario antes de empezar

1. Dirección exacta (para Google y Booking).
2. Capacidad: huéspedes, habitaciones, camas, baños, m².
3. Precio base por noche y reglas por persona.
4. Reglas de la casa: mascotas, fiestas, check-in/out, parqueadero.
5. **Impuestos en Booking: sin IVA** (el dueño no es responsable de IVA). En el registro de Booking **sí aparece la pregunta de IVA**: responder **NO**. En Catedral y FullLife se marcó "sí" por error y por eso quedó el 19 %. Si en el alta queda "IVA 19 % no incluido", el cliente ve +19 % y la competencia luce más barata. Si quedó puesto, pedir a Booking que lo quite (ver CONOCIMIENTO-IA §4).
5. Fotos. Si ya están en Airbnb, se sacan de ahí (ver §8).
6. Si quiere publicar Airbnb ya. **Solo con su orden explícita.**

---

## 2. App (reservation.nova-inns.pro)

- Sal Gamma ya existe. Revisar nombre interno, capacidad y precio.
- El calendario asigna un color por apartamento (`apartmentColor`). Mirar que el color nuevo se distinga de los otros dos.
- **No tocar la base de datos.** Si algo falla, se corrige en el código y se despliega con un tag (`vX.Y.Z` = deploy automático; ver PLAYBOOK §9).

## 3. Airbnb

- El anuncio existe con estado "Pronto para publicar". **Publicarlo solo cuando el usuario lo ordene.**
- Antes de publicar, revisar: fotos, precio, reglas, capacidad y calendario. Política: máximo **1 mes de anticipación**.
- Bloqueos y notas: `pt.airbnb.com/multicalendar/<listingId>/edit-selected-dates/<desde>/<última-noche>` → X (bloquear) → "Adicionar observação" (máx. 100 caracteres) → Salvar.
- Precio que ve un cliente: buscar como cliente en `www.airbnb.com.co/rooms/<id>?check_in=...&check_out=...`. No reservar; si cae en "Confirma y paga", salir.

## 4. Booking (extranet)

- **El usuario inicia sesión.** Yo nunca escribo contraseñas, ni con autocompletar.
- **Prohibido usar links directos profundos: tumban la sesión.** Se navega solo con clics: inicio del grupo → nombre de la propiedad (abre pestaña nueva) → menú.
- Para crear la propiedad se usa el grupo actual (hotel_account 24953051).
- Configuración que ya usan las otras dos:
  - Precio por persona: 3–4 personas sin descuento (−COP 1), 2 personas −10 %, 1 persona −15 %.
  - Disponibilidad máxima de 1 mes. Ojo: las fechas que ya estaban abiertas siguen vendiéndose con la tarifa "Fully flexible".
  - **No** pedir tarjeta de crédito. Al usuario le dio problemas.
  - Genius queda inactivo hasta tener reseñas.
- **No hay sincronización iCal** entre Booking y Airbnb (se quitó el 15 nov 2026). Los bloqueos cruzados se hacen a mano, siempre.

## 5. WhatsApp Business: catálogo

Se hace en web.whatsapp.com (la cuenta es Business).

1. Barra izquierda, icono de tienda (**Ferramentas comerciais**) → **Catálogo** → **Adicionar item**.
2. Fotos: se suben al `input[type=file]` (múltiple, hasta 10, en una sola llamada si suman menos de 10 MB).
3. Campos:
   - Nome: "Apartamento Sal Gamma".
   - Preço: "desde" por noche.
   - Descrição: capacidad + "Precio por noche desde (varía según fecha y número de personas). Escríbenos tus fechas…"
   - Link: el anuncio de Airbnb.
   - **País de origem: Colômbia** (obligatorio) → Salvar.
4. **Adicionar ao catálogo.** Queda "en análisis" con Meta (minutos a horas).
5. Para borrar o ocultar un ítem: pasar el mouse sobre él → flecha **⌄** → Apagar. **Ojo:** el botón de arriba a la derecha en la vista del ítem es **"Anunciar"** (crear un anuncio pago), no "editar".
   - Borrar es una acción que el usuario hace él mismo o confirma.

Mensajes automáticos:
- La **bienvenida y la ausencia solo se configuran desde el celular** (Herramientas para la empresa). Ya están hechos.
- En la web solo hay **Respuestas rápidas** y **Listas**.

## 6. Google Business Profile

Panel: `business.google.com/locations`. La edición se hace desde la búsqueda de Google (panel "Tu negocio en Google").

**Crear la ficha nueva (Sal Gamma):**
- Botón "Add business".
- Categoría de alojamiento: "Casa de huéspedes" u "Hotel de larga estancia". **No cambiarla a una que no sea de alojamiento:** se perderían "Detalles del hotel" y "Editar tarifas", que muestran los precios de Booking.
- Google pide **verificación** (video del lugar o código). Esa parte la hace el usuario.

**Editar** (Editar perfil → pestañas Acerca de / Contacto / Ubicación / Horario / Más):
- Nombre: cambiarlo deja la ficha "pendiente" unos ~10 min; no se pierde la ficha ni sus interacciones.
- Contacto → **Usuario de chat** → Agregar chat → WhatsApp → `https://wa.me/573015127450`.
- Contacto → **Sitio web** → link de Airbnb del apartamento.
- **Las fichas de alojamiento NO tienen campo de descripción.**

**Fotos.** El editor de la búsqueda va en un iframe donde no se encuentran los inputs. Hay que abrir directo:
- `https://www.google.com/local/business/<ID>/promote/photos/add`: 10 fotos (input múltiple).
- `.../promote/photos/cover`: portada (una foto del apartamento, no el logo).
- `.../promote/photos/logo`: logo → recorte → Save (botón abajo a la derecha).
- `.../promote/photos/mediatool`: ver estado. La portada pendiente no se ve al recargar.
- El `<ID>` sale del hash de la búsqueda al hacer clic en "Fotos": `#mpd=~<ID>/promote/photos/...`.

**Logo:** `frontNovaInns/public/assets/images/LogoNovaInns.png` es blanco con fondo transparente, así que hay que ponerlo sobre fondo oscuro:
`ffmpeg -f lavfi -i color=c=0x1c1c1f:s=720x720 -i LogoNovaInns.png -filter_complex "[1]scale=500:-1[l];[0][l]overlay=(W-w)/2:(H-h)/2" -frames:v 1 logo.png`

**Pin del mapa (ojo):** la dirección escrita y el pin son datos distintos. FullLife tenía el pin al otro lado de la Calle 14. Se corrige en Editar perfil → Ubicación → "Ubicación de la empresa" → **Ajustar**: el pin queda fijo en el centro y se arrastra el mapa. **Mejor que lo ponga el usuario**, porque sabe dónde está la puerta (mi intento quedó mal; él lo corrigió el 2 dic 2026). En la ficha nueva, revisar el pin apenas se cree.

**"Dos fichas" en Maps (normal):** al buscar el apartamento salen dos resultados. Uno es la ficha de Google Business ("Guest house", con teléfono y reseñas). El otro es el anuncio de **alquiler vacacional que Google arma con los datos de Booking/Bluepillow** (nombre de Booking + tipo de habitación, ej. "Apartamento Catedral Alfa - Three-Bedroom Apartment", con precios y "Visit site"). Ese segundo no se puede borrar ni editar desde Google Business; se cambia desde Booking. No es un duplicado.
- La dirección de FullLife en Google tiene campos mal: Suburbio="Casa", Ciudad="La Esmeralda" (debería ser barrio La Esmeralda, ciudad Zipaquirá). No se tocó para no provocar otra verificación.

**Link de reseñas:** `https://www.google.com/local/business/<ID>/promote/reviewsolicitation`; leer `https://g.page/r/...` del texto. Se le manda al huésped en el check-out.

Todo queda "pendiente" en revisión de Google, de 10 min a 1–2 días.

## 7. Reservas: flujo diario (resumen; el detalle está en PLAYBOOK)

1. **Reserva de Booking:** registrarla en la app con precio "sujeto a comisión", acompañantes vacíos y observaciones completas. Bloquear en Airbnb con nota.
2. **Reserva de Airbnb:** primero mirar que no choque en Booking, después cerrar esas noches en Booking (Calendario → arrastrar el rango → Cerrado → Guardar → "Los cambios se han guardado correctamente").
3. **Reserva directa (WhatsApp):** crearla en la app con plataforma Directo y cerrar las noches en Booking y Airbnb.
   - Ojo: otra sesión o NovaAI puede crear un duplicado. Revisar la lista después de crear.
4. **Cédulas:**
   1. Enderezar y recortar cada cara (ffmpeg `perspective=...` → 1200x757 PNG en Descargas).
   2. ChatGPT: un solo chat (frente, esperar, luego reverso en el mismo chat), prompt corto: "Mejora la calidad de este documento, mejora la iluminación, no inventes data, y USA tu modelo de imágenes."
   3. Descargar con JS (anchor `download`) y **comparar cada dato** con la original.
   4. Subirlas a la reserva y llenar nombre, CC, fecha y lugar de nacimiento.
   5. Mandar los archivos a la Papelera cuando el usuario diga.
   - Muchas veces solo llega la cédula de quien reserva.
5. **Mensajes al huésped:** solo se envían con el OK del usuario sobre el texto. Cuidado con la hora de llegada que pone Booking: puede venir corrida 12 h.

## 8. Trucos técnicos aprendidos

- **Fotos de un anuncio de Airbnb:**
  - En `airbnb.com.co/rooms/<id>/photos`, sacar del HTML los `Hosting-<id>/original/<uuid>.(png|jpeg)`, en orden.
  - Descargar `https://a0.muscache.com/im/pictures/hosting/Hosting-<id>/original/<uuid>?im_w=1440`.
  - Pasar a JPEG con `sips -s format jpeg -Z 1600`.
- **Subir archivos con Claude in Chrome:**
  - Copiarlos antes al scratchpad.
  - Máximo ~10 MB por llamada de `file_upload`.
  - Los inputs ocultos se marcan con `aria-label` por JS y luego se buscan con `find`.
- **Grupo de pestañas:** se pierde entre turnos. `navigate` sin tabId crea uno nuevo; nunca usar pestañas del usuario.
- **Formularios de la app:**
  - Escribir el nombre y la cédula, y verificar con JS (a veces la primera escritura no entra).
  - Fechas con `form_input` en formato "YYYY-MM-DD".
  - Observaciones con el setter nativo + eventos `input`/`blur`.
  - Después de guardar, recargar y verificar.
- **Nunca:** clic en "Borrar" de la app, "Substituir" de notas de Airbnb, ni borrar cosas del usuario sin su confirmación.

## 9. Checklist para lanzar Sal Gamma

- [ ] Pedir los datos de §1.
- [ ] App: revisar el apartamento, la capacidad y el color en el calendario.
- [ ] Airbnb: revisar el anuncio → publicar **solo con orden**.
- [ ] Booking: crear la propiedad (el usuario inicia sesión), precios por persona, disponibilidad de 1 mes, sin tarjeta.
- [ ] Anotar los IDs nuevos en §0, en `PLAYBOOK-RESERVAS.md §2` y en la memoria.
- [ ] WhatsApp: ítem de catálogo con 10 fotos, precio "desde", link y país.
- [ ] Google Business: crear la ficha → el usuario verifica → fotos, portada, logo, web, WhatsApp → link de reseña.
- [ ] Respuesta rápida de WhatsApp con el link de reseña de cada apartamento (opcional).
- [ ] Rutina diaria: incluir Sal Gamma en las revisiones de llegadas y salidas y en los bloqueos cruzados.

---

## 10. Fotos de los apartamentos (celular + IA, sin fotógrafo)

El dueño decidió **no contratar fotógrafo**: las fotos se toman con su celular y se mejoran con IA. **Sesión de renovación planeada para la semana del 7–13 dic 2026, en TODOS los apartamentos**, porque cambiaron cosas desde las fotos actuales.

**Cuántas fotos:**
- Airbnb pide mínimo 5 y permite hasta 100.
- Lo recomendado son **20–30 de calidad**: cada espacio con su foto asignada en el recorrido de Airbnb y 2–3 por habitación o sala.
- En dic 2026 Catedral tenía 22 y FullLife 24, así que la cantidad está bien. Lo que mueve las reservas son **las 5 primeras** y la **portada**.

Guía por espacio:

| Espacio | Fotos |
|---|---|
| Sala / comedor | 3–4 |
| Cada habitación | 2–3 |
| Cocina | 2–3 |
| Baño | 1–2 c/u |
| Vista / balcón | 1–2 |
| Fachada / entrada / parqueadero | 1–2 |
| Detalles "lifestyle" (mata, café, toallas) | 2–4, **nunca entre las 5 primeras** |
| Zipaquirá (Catedral de Sal, parque) | 1–3 |

**Orden de las 5 primeras:**
1. La más impactante.
2. Habitación principal.
3. Sala.
4. Cocina.
5. Baño o vista.

La portada: horizontal, de día y con mucha luz.

**Cómo tomarlas (celular):**
- Entre 10 am y 3 pm, con cortinas abiertas y todas las luces prendidas.
- Lente 0.5x desde una esquina, a 1–2 pasos de la pared.
- Celular a la altura del pecho, derecho, con la cuadrícula activada. Las verticales tienen que quedar rectas.
- HDR activado y foto **siempre horizontal**.
- Preparar antes: camas tendidas iguales, toallas dobladas, sin cables, bolsas ni cosas personales, tapa del inodoro abajo.
- Tomar 5–6 por espacio desde ángulos distintos, unas 40–60 por apartamento, para después escoger.

**Paso 0: video de reconocimiento** (idea del dueño, 2 dic 2026):
- El dueño graba un video recorriendo cada apartamento: horizontal, lento, 360° por espacio, narrado, 3–5 min. Lo pasa sin comprimir (AirDrop o cable, no WhatsApp) a Descargas como `<apto>.mov`.
- Claude saca fotogramas con `ffmpeg -i <apto>.mov -vf fps=1/2,scale=1280:-1 frames/%03d.jpg` y el audio con whisper.cpp (modelo en `~/Movies/gympranknova/whisper/`).
- Con eso entrega un **plan de fotos**: encuadre por espacio con marca de tiempo, qué quitar antes, a qué hora cada cuarto, orden, portada y las 5 primeras, y qué fotos actuales de Airbnb reemplazar.
- Los fotogramas **no** son fotos finales: solo sirven para planear.

**Flujo de edición:**
1. El dueño pasa las fotos a Descargas, una carpeta por apartamento.
2. Claude escoge las mejores 20–25 por apartamento, las endereza y recorta (ffmpeg), y las ajusta de tamaño.
3. Ajuste de luz y retoques pequeños en **PhotoCraft** (ArtCraft, controlado por Claude vía MCP; ver la memoria `artcraft-setup`):
   - `filter.cameraRaw`: exposición, bajar altas luces, subir sombras, temperatura un poco más fría.
   - Quitar enchufes o manchas en pared lisa: selección + `edit.contentAwareFill`.
   - **No sirve para quitar objetos grandes** (sillas, muebles): deja manchas. Para eso, otra herramienta o volver a tomar la foto.
4. Fotos con poca luz: **ChatGPT**, un chat nuevo por foto, con el prompt "Mejora la iluminación y nitidez de esta foto de un apartamento, no cambies ni agregues ningún objeto, mueble ni detalle". Revisar que no haya inventado nada.
5. Apps gratis en el celular como alternativa: Snapseed (perspectiva), Lightroom móvil (Auto + Upright), Borrador mágico de Google Fotos.
6. Ordenar (5 primeras fuertes) y subir a **Airbnb** (asignando cada foto a su espacio en el recorrido), **Booking**, **WhatsApp** (catálogo) y **Google Business** (fotos + portada).

**Regla con la IA: mejorar sí, inventar no.** Luz, color, enderezar y quitar un cable está bien. Cambiar muebles, agrandar espacios o poner una vista o un cielo falso no: Airbnb lo prohíbe y trae malas reseñas.
