# 📋 ESTADO DEL PROYECTO — Car Seat Clinic Center

> Documento de progreso para humanos y para cualquier IA que continúe el
> proyecto (Claude, Codex, Antigravity…). **Léelo junto con [AGENTS.md](AGENTS.md).**
> Mantenlo actualizado al terminar cada tanda de trabajo.
> Última actualización: ver historial de git.

Web en vivo: https://carseatclinic.com.pa/ · Repo: `Lulago3003/carseatclinicc`
Supabase ref: `fahqjwnwoznaerrwgdmc` · WhatsApp real: 6674-3012

> ⚠️ **PRIMERO QUE TODO:** corre en Supabase → SQL Editor los archivos
> `supabase-admin.sql` (cierra el panel) y `supabase-limpiar-pruebas.sql`
> (borra unas solicitudes de prueba del CRM). Ver la sección de abajo.

---

## 🆕 REESTRUCTURACIÓN (julio 2026)

- [x] **El sitio ahora tiene pestañas de verdad**: Inicio · Tienda · Alquiler ·
      Servicios · Preguntas · Contacto, iguales en todas las páginas.
- [x] **`tienda.html` (nueva)**: el catálogo completo (filtros, buscador, orden,
      ficha, comparador y carrito) salió de la portada y vive aquí. Acepta
      `tienda.html?cat=booster` para llegar ya filtrado.
- [x] **`alquiler.html` (nueva)**: el alquiler **ya no está en la página de
      comprar**. Tiene su propia página con equipo disponible, cómo funciona,
      disponibilidades publicadas, formulario de solicitud y preguntas del
      alquiler. La familia no puede escribir una fecha libre.
      Desde la ficha de una silla, "Alquilar" lleva aquí con el modelo ya puesto
      (`alquiler.html?modelo=...&equipo=...`).
- [x] **`index.html` es ahora la portada**: hero, confianza, 4 destacados que
      llevan a la tienda, guía por etapas, test, ruta segura, servicios,
      nosotros, testimonios, cita y contacto.
- [x] **`servicios.html`**: se le quitó el alquiler (ahora enlaza a su página) y
      se le agregó **Revisión de seguridad**.
- [x] **Checkout que termina en WhatsApp**: el cliente agrega al carrito, pulsa
      finalizar, llena nombre/teléfono/dirección/notas y el pedido completo se
      abre en WhatsApp listo para enviar. Funciona igual si los precios están en
      "Consultar" (manda una cotización). El botón de pago con tarjeta sigue
      oculto tras `CONFIG.pago.activo` para cuando haya pasarela.
- [x] **`js/shell.js` (nuevo)**: el carrito, el checkout, la ficha, el login, el
      chat y los botones flotantes se insertan solos en todas las páginas. Ya no
      están copiados en cada HTML → el carrito funciona en todo el sitio.
- [x] **`scripts/sync-layout.mjs` (nuevo)**: copia el menú y el pie a las 7
      páginas de una vez, y pone `?v=fecha` a css/js para vencer la caché.
- [x] **`scripts/site-check.mjs` (nuevo)**: avisa si un menú quedó distinto,
      falta un script o hay un enlace/ancla roto.
- [x] **Rediseño visual**: encabezado tipo pestañas que ya no se amontona (pasa a
      menú hamburguesa desde 1000px), pie de página de 4 columnas con las dos
      cuentas de Instagram, portadas propias para Tienda y Alquiler, tarjetas de
      equipo, pasos "cómo funciona" y disponibilidades de alquiler a tamaño normal.

- [x] **Sección de Instagram en la portada**: "Lo último que publicamos" con las
      publicaciones de la cuenta **oficial @carseatclinicc**, debajo de la franja
      de confianza. Cabecera tipo perfil (foto, arroba, botón Seguir) + tarjetas
      con la publicación real incrustada. En teléfono es un riel que se desliza
      de lado. Se edita pegando enlaces en `js/data.js` → `INSTAGRAM.publicaciones`;
      con la lista vacía se convierte sola en "Síguenos en Instagram".
- [x] **Novedades de Instagram desde el CRM**: nueva pestaña **Instagram** en
      `admin.html`. La administradora pega un enlace de post o Reel, escribe un
      título/mensaje, puede ocultarlo en una fecha y marcar una sola publicación
      como destacada. Puede además subir la foto que se verá en la tarjeta para
      que cargue bonita y rápida. Esa novedad aparece como franja arriba de todas
      las páginas y también entra a la sección de la portada. No se piden ni
      guardan claves de Facebook/Instagram. Código: `supabase-instagram.sql`,
      `js/supabase.js`, `js/admin.js`, `js/store.js` y `js/shell.js`.

- [x] **Mejoras de diseño (julio 2026)**, medidas en teléfono de 375px:
      (1) **Pop-up del boletín**: antes salía a los 16 s y tapaba el 40% de la
      pantalla (los botones del hero, el contacto, los filtros). Ahora aparece
      solo cuando la persona ya bajó más de media página, es una franja
      compacta ARRIBA del asistente y del WhatsApp, no sale si hay una ventana
      abierta o si está comparando sillas, y se retira sola al llegar al
      formulario del pie (no ofrece lo mismo dos veces).
      (2) **Catálogo a 2 columnas**: estaba a 1 sola y cada tarjeta medía
      ~800px, o sea ~20.000px de scroll para 26 productos. Ahora la tarjeta
      mide 414px. En la tarjeta angosta se ocultan descripción, categoría y
      "recomendado para" (se ven en la ficha) y el botón de texto baja a su
      propia línea para no pisar el precio.
      (3) **Portada más corta**: de 15.698px a ~14.100px. Guía por etapas y
      ruta segura se quedan en 2 columnas (la tarjeta de ruta pasa a vertical
      para que no se salgan los títulos) y las tarjetas de servicio bajan de
      300 a 210px.
      (4) **Sin jerga interna**: se quitaron "Foto editable", "Galería
      disponible" y "Compatibilidad guiada" de las tarjetas (eran notas del
      proyecto, no info para la clienta).
      (5) **Emojis a íconos SVG**: carrito, calendario, comparar, WhatsApp y
      check ahora usan el mismo set de líneas del resto del sitio, en vez de
      emojis que cambian de forma según el teléfono.
      (6) **Sin destacado arbitrario**: el primer producto ocupaba doble ancho
      solo por salir primero, no por ser un destacado real.

- [x] **Grupos de productos + menú desplegable (30 jul 2026)**: la tienda se
      separa por GRUPOS igual que la referencia (Premium Baby): **Sillas de
      auto, Sillas de comer, A dormir, Accesorios**. El encabezado tiene "Tienda"
      con submenú (en teléfono se abre con el chevron), los filtros de la tienda
      separan por grupo y el panel usa un desplegable agrupado (`<optgroup>`)
      para clasificar cada producto. Fuente única en `js/data.js` → `GRUPOS` y
      `CATEGORIAS`: para agregar un grupo o mover una categoría se edita solo ahí.
      Los grupos sin productos aún (p. ej. "Sillas de comer") muestran una
      invitación cálida a escribir por WhatsApp en vez de una tienda vacía.
      Código: `js/data.js`, `js/store.js`, `js/admin.js`, `js/shell.js`,
      `scripts/sync-layout.mjs`, `css/styles.css`.
- [x] **Botón "Comprar por WhatsApp" en cada ficha (30 jul 2026)**: como en la
      referencia. Abre WhatsApp con el producto (y su precio) ya escrito, para
      quien prefiere resolver dudas o comprar por ese canal. Sale también en
      productos agotados ("te avisamos cuando vuelva"). Código: `js/store.js`.
- [x] **Servicios alineados a la clienta (30 jul 2026)**: los 3 pilares que pidió
      quedan al frente — **alquiler**, **limpieza de sillas y coches de paseo**
      (antes solo decía silla) y **asesoría de uso e instalación**. Se conservan
      chequeo y atención a domicilio. Código: `js/data.js` (`SERVICIOS`),
      `index.html` (tarjetas), `servicios.html` (sección de limpieza).
- [x] **Pulido de la navegación por grupos (30 jul 2026)**: (1) **sub-filtros**
      dentro de un grupo (ej. "Sillas de auto" → Recién nacidos/Convertible/
      360°/Booster), solo con los tipos que tienen productos; (2) la ficha
      muestra la **migaja** Inicio / Grupo / categoría; (3) el **pie** ("Comprar")
      lista los grupos; (4) el **asistente** reconoce "silla de comer/trona" y
      "cuna/moisés/dormir"; (5) **ilustraciones de respaldo** propias para silla
      de comer y cuna cuando el producto no tiene foto. Los GRUPOS y SERVICIOS
      se mantienen en código a propósito (estables); se agregan/renombran a
      pedido. Código: `js/store.js`, `js/chat-widget.js`, `css/styles.css`,
      `scripts/sync-layout.mjs`.

### ⬜ Pendiente de esta tanda
- [x] **Novedades de Instagram activadas**: la tabla y los permisos ya están
      configurados en Supabase. Desde el CRM se agregan los enlaces y las fotos,
      sin tocar código.
- [ ] **Historias (stories)**: no salen sin la API Graph de Meta (cuenta de
      empresa + app + token renovable). Decidir si vale la pena montarlo.

- [x] **Asistente local mucho más completo** (`js/chat-assistant.js`), **sin
      ningún costo** (sigue siendo 100% local, no llama a ninguna IA de pago).
      Entiende 5 temas nuevos: alquiler de equipo (coche/corral/cuna, distinto
      de comprar en la tienda), "¿me conviene comprar o alquilar?", "¿cuándo
      cambio de silla?", regalos/gift cards, y preguntas sobre Instagram
      (menciona las dos cuentas). Los rangos de peso/edad que usa ahora son
      los mismos números que la guía por etapas y el test de la portada, para
      que nunca se contradigan entre sí.
- [x] **Arreglados 2 bugs reales que dejó la reestructuración en páginas**: el
      botón "Reservar horario" del chat, cuando la duda era de alquiler,
      llevaba al formulario de citas del Inicio en vez de a `alquiler.html`
      (y viceversa: una duda de instalación en `alquiler.html` intentaba usar
      el selector de esa página, que solo tiene la opción "Alquiler"). El
      botón "Ver catálogo" del chat todavía apuntaba a `index.html#productos`,
      una sección que ya no existe ahí (el catálogo vive en `tienda.html`).
      Los tres casos ya redirigen a la página correcta.

---

## ✅ HECHO

**Tienda**
- [x] Tarjetas de producto: miniaturas visibles, contador de fotos, respaldo visual y animaciones. (El "destacado" de doble ancho se quitó: dependía del orden, no de una decisión real.)
- [x] Catálogo desde Supabase (29 productos del inventario real: nombre, marca, stock, categoría, descripción, características).
- [x] Fotos reales alojadas en el repo (`assets/productos/`, rutas relativas) + galerías por producto.
- [x] Categorías: recién nacidos, convertibles, 360°, combinadas, booster, accesorios, limpieza, gift cards.
- [x] Filtros (tipo / marca / precio) + orden + contador.
- [x] Ficha de producto: galería con miniaturas, cantidad, miga de pan, características.
- [x] "Encuentra tu silla ideal" (cuestionario que recomienda silla).
- [x] Carrito persistente + checkout **sin registro obligatorio**: se compra con
      nombre y teléfono y el pedido se manda por WhatsApp. Quien ya tiene cuenta
      la sigue usando para ver sus pedidos.
- [x] **Carrito de cotización**: ahora se puede **agregar al carrito cualquier producto aunque diga "Consultar"** (sin precio). El carrito muestra "Consultar"/"A cotizar" y el botón pasa a **"Solicitar cotización por WhatsApp"** (manda la lista, sin pago/login). Cuando haya precios reales, vuelve al checkout normal.
- [x] **Barra de búsqueda** en el catálogo (`#shopSearch`): filtra por nombre, marca, etapa o recomendado.
- [x] **Comprar o Alquilar por producto**: en la ficha de cada silla (categorías de sillas/booster) hay botón "🛒 Agregar a mi cotización/carrito" y "📅 Ver fechas de alquiler" (abre la página con el equipo preseleccionado y muestra solo las disponibilidades publicadas → llega al CRM). Nota visible de "🔧 incluye opción de instalación".
- [x] **Íconos de contacto** con SVG (ubicación, horario, email y **logo de Instagram**) en lugar de emojis.
- [x] Etiqueta **"📅 También en alquiler"** en las tarjetas de sillas/booster del catálogo.
- [x] **Confirmación visible** al reservar cita/alquiler (banner verde "¡Recibimos tu solicitud!") además del WhatsApp.
- [x] Revisado **responsive (teléfono)**: catálogo, ficha (comprar/alquilar), disponibilidad de alquiler, buscador y CRM (embudo/estadísticas) sin desbordes en 390px.
- [x] **El asistente recomienda con modelos + enlace**: tras una respuesta sobre sillas, muestra los **nombres reales del catálogo** y un botón "Ver [tipo] →" que abre el catálogo filtrado por esa etapa (`window.CSC_showCatalog` / `window.CSC_PRODUCTS`).
- [x] Precios en modo "Consultar / Cotizar por WhatsApp" + etiqueta de descuento "-X%" automática.
- [x] **Comparador de sillas**: botón "⇄ Comparar" en las tarjetas de sillas/booster (hasta 3), barra flotante abajo y modal con tabla lado a lado (foto, precio, etapa, marca, disponibilidad, características) + botón de asesoría por WhatsApp con los modelos elegidos. Código: `toggleCompare/openCompare` en `store.js`, estilos `.cmpbar`/`.cmp__table`.
- [x] **Guía por edad/peso** ("¿Qué silla le toca a tu pequeño?"): 4 etapas clickeables (recién nacido → convertible → combinada → booster) que filtran el catálogo, + consejo de contramarcha con enlace a sillas 360°. Sección `#guia-etapas` en la home, estilos `.gstep`.
- [x] **Bloque de reseñas de Google** bajo los testimonios: logo de Google, 5.0 estrellas y botones "Déjanos tu reseña" / "Ver todas las reseñas". El enlace directo se pone en `CONFIG.googleReviewUrl` (si está vacío abre la ficha de Google Maps).
- [x] Velocidad: precarga (`preload`) de la primera foto del hero para que la portada cargue más rápido; las fotos de productos ya usan lazy loading.

**Confianza / contenido**
- [x] Hero con carrusel de fotos (rota cada 4s, clickeable).
- [x] 3 pilares, Servicios, Recursos de seguridad, Testimonios (de ejemplo), Nosotros.
- [x] **Pagina de servicios aparte** (`servicios.html`): Venta, Alquiler (estilo reserva de hotel) y Limpieza en grande, con fotos y secciones alternadas. En la home, **Servicios** son 3 tarjetas grandes con foto que llevan a esa pagina (`servicios.html#venta/#alquiler/#limpieza`). JS ligero propio en `js/servicios.js` (menu movil, enlaces WhatsApp, comparador).
- [x] Seccion **Limpieza: antes y despues** con comparador deslizable (imagen sucia -> limpia) en `servicios.html`: se autoanima al entrar en pantalla, se arrastra con mouse/dedo, soporta teclado y respeta "reducir movimiento". Imagenes en `assets/limpieza/`.
- [x] Orden de la home (optimizado con CRO): Hero -> Franja de confianza -> Catalogo -> Encuentra tu silla -> Ruta segura -> Servicios (tarjetas) -> Nosotros -> Testimonios -> Cita -> Contacto. Fondos beige/blanco alternados. Quitado el "1:1" confuso del hero. Se elimino "Proceso simple" (journey) por redundante.
- [x] **Página de Preguntas Frecuentes** (`faq.html`): acordeón con 15 preguntas en 4 grupos (productos/compra, envíos/pagos, servicios, seguridad), enlazada en el menú (FAQ) y los pies de página. Usa `<details>` nativo + chat IA. Refuerza la info que da el asistente.
- [x] Los "3 pilares" (Seguridad infantil, simple y clara) se movieron de la home a `servicios.html` (antes del CTA final), con enlaces arreglados: test -> `index.html#encuentra`, "Aprende lo que importa" -> WhatsApp (antes apuntaba a Recursos, ya oculto), ayuda -> `index.html#citas`. Quitado el texto "1:1". Se quito "Recursos" del menu en ambas paginas.
- [x] **Alquiler para viajes** y **Recursos de seguridad** estan OCULTAS en la home (guardadas como comentario `GUARDADO ... FIN GUARDADO` en `index.html`, faciles de reactivar). El alquiler completo sigue en `servicios.html`. Se quito el enlace "Recursos" del menu.
- [x] "Ruta segura" rediseñada limpia: 4 tarjetas alineadas (Paso 1-4: Diagnostico, Compatibilidad, Instalacion, Seguimiento) con icono + etiqueta + titulo + texto, sobre banda verde. Clases `.route-steps`/`.rstep` (se quitaron las `.route-card` recargadas con destellos/lineas).
- [x] Reserva de cita (por WhatsApp), Newsletter (footer + pop-up).
- [x] **Disponibilidad controlada para alquiler**: Glenda crea desde CRM → Alquiler los bloques reales por equipo, fecha de entrega, devolución y horarios. La web deja escoger únicamente uno de esos bloques; no hay calendario libre. La solicitud queda como **Reserva pendiente** y no pasa a operación hasta que Glenda marque `Reservado` o `Ganado`. Código: `supabase-disponibilidad-alquiler.sql`, `js/supabase.js`, `js/admin.js`, `js/store.js` y estilos `.rental-options`.
- [x] Sección **Alquiler para viajes**: imagen real, pasos, CTA y formulario con equipo, disponibilidad publicada, entrega, recogida, edad/peso e instalación opcional.
- [x] Contacto + mapa + **QR de Waze** ("cómo llegar").

**Cuenta / auth**
- [x] Registro e inicio de sesión (correo + Google). `is_admin()` por correo.
- [x] **Acceso al panel cerrado** (jul 2026): se quitaron del código el usuario
      `admin`/`admin` y la contraseña de la cuenta admin. Ahora solo se entra con
      correo y contraseña reales (o Google) de alguien en `CONFIG.adminEmails`.
- [x] **Accesos autorizados del CRM**: `luislassogonzalez@gmail.com` y
      `sripanama1@gmail.com`. La cuenta antigua `admin@carseatclinic.app` fue
      eliminada desde Supabase por seguridad. Falta ejecutar la versión actual de
      `supabase-admin.sql` para aplicar la misma lista en el servidor.

**CRM (panel `admin.html`) "Centro de control"**
- [x] Dashboard (resumen), Productos (lista + editor con varias fotos, características, stock), buscador, filtros.
- [x] Pedidos con estados (nuevo → pagado → listo para instalar…) y contacto por WhatsApp.
- [x] Conversaciones del chat (ver abajo).
- [x] Nueva pestaña **Solicitudes**: calendario de solicitudes, filtros por tipo/estado, tarjetas de casos, cambio de estado, resumen copiable y botón de WhatsApp.
- [x] Nueva pestaña separada **Alquiler**: muestra únicamente alquileres, con búsqueda, filtro por estado, contador de entregas/devoluciones del día, exportación CSV y las mismas acciones de seguimiento, notas y WhatsApp. Las solicitudes generales siguen reunidas en **Solicitudes**.
- [x] **CRM potenciado (6 mejoras)**: (1) **Embudo de ventas** Nuevo→Reserva pendiente→Contactado→Cotizado→Ganado/Perdido con conteos y botón "Avanzar"; (2) **Notas + fecha de seguimiento** por consulta (guarda en `details`, marca "vencido"); (3) **Resumen IA** de cada conversación (botón que llama a la Edge Function); (4) **Estadísticas** (consultas total/hoy/semana, ganados, barras por día, temas top); (5) **Badges de "nuevos"** en pestañas Solicitudes/Pedidos/Conversaciones; (6) **Exportar a Excel/CSV**. Código en `js/admin.js` + `DB.updateLead` en `supabase.js` + estilos en `styles.css`.
- [x] Captura de leads/casos en `crm_leads`: citas, reservas sugeridas, consultas de IA, revisión de silla, lavado, instalación y cotización. Funciona con Supabase si se corre `supabase-crm-atencion.sql` y se activa `CONFIG.crm.guardarSolicitudes=true`; mientras tanto usa `localStorage`.
- [x] CRM reconoce solicitudes de **alquiler** como tipo propio: badge, dias, equipo, entrega, devolucion, recogida, edad/peso y resumen listo para WhatsApp.
- [x] **Cierre y mejora del CRM (27 jul 2026)**: las solicitudes se ordenan de verdad por seguimiento vencido, reserva pendiente, cita de hoy, prioridad y fecha; la cola aparece antes que estadísticas en teléfono y las tarjetas/conversaciones quedan compactas. Se separaron las notas internas de las instrucciones de la clienta, los pedidos ya no aparecen como citas, las fechas usan el día local de Panamá y el buscador cubre productos, dirección, notas y demás detalles.
- [x] **Seguimiento seguro**: el chat ya no duplica solicitudes al reservar, la reserva del chat se cierra al completar el formulario real, y el CRM avisa cuando un cambio solo quedó guardado en el navegador porque Supabase no lo confirmó. Pruebas: `scripts/admin-crm-check.mjs` + `scripts/crm-data-check.mjs`.
- [x] **Ofertas claras desde el CRM**: cada producto tiene el interruptor “Este producto está en oferta”, precio normal, precio de oferta y cálculo de ahorro/porcentaje en vivo. El panel muestra contador, filtro y lista de ofertas activas; las filas resaltan el descuento. La tienda, ficha y comparador muestran “Oferta”, precio anterior, precio actual y ahorro. Se valida que el precio normal sea mayor y no se necesita SQL nuevo.
- [x] **CRM más seguro y rápido de usar (30 jul 2026)**: (1) el editor de
      productos **avisa antes de cerrar si hay cambios sin guardar** — antes,
      tocar fuera de la ventana borraba en silencio las fotos y el texto ya
      escritos (además, Cerrar/Cancelar pasaban el evento a `closeEditor` y por
      eso cerraban siempre sin preguntar); (2) botón **"Duplicar"** por producto,
      que abre una copia con todo el contenido pero **sin reusar el id**, para
      cargar varios productos parecidos sin reescribir todo; (3) el **filtro por
      categoría muestra el conteo** por categoría y por grupo, y se recalcula al
      cambiar el inventario (antes se armaba antes de cargar los productos, así
      que siempre mostraba cero); (4) los fallos al guardar producto, precio,
      stock, borrado o estado de pedido ahora se traducen a una **instrucción
      accionable** (permisos, conexión o tabla sin activar) en vez de un error
      técnico. Verificado: la escritura anónima está bloqueada por RLS y los
      datos de clientes no son legibles desde la web pública.
      Código: `js/admin.js`.
- [x] **Novedades de Instagram administrables**: el CRM ya permite destacar una
      publicación real encima de la web, editar su mensaje, ocultarla o eliminarla.
      Puede añadirse una foto propia para una tarjeta más bonita y el guardado de
      la destacada es atómico: una publicación anterior no se pierde si falla la
      nueva. La integración automática de Meta se puede conectar después sin
      rehacer esta experiencia ni exponer contraseñas en el sitio.

**Asistente con IA (estructura)**
- [x] Chat flotante en la web con asistente inteligente local: responde dudas comunes, pide datos si faltan y ofrece WhatsApp cuando hace falta asesor. (Guía: `CHATBOT.md`)
- [x] Motor local en `js/chat-assistant.js`: entiende silla ideal, precio, instalación/servicios, choque, saludo, lavado, revisión de vencimiento/uso y reservas; orienta por edad/peso/estatura y no inventa precios. **Ampliado**: horario, ubicación, envíos, formas de pago, garantía/marcas, cómo instalar (ISOFIX/contramarcha) y agradecimientos. Usa datos de CONFIG (horario, ubicación) via `ctx`.
- [x] El asistente entiende alquiler/renta y pide datos de reserva: equipo, fechas, entrega, recogida, edad/peso y si necesita instalacion.
- [x] **Derivación directa a WhatsApp (29 jul 2026)**: el saludo es corto y las preguntas simples se responden dentro del chat. Cotización, alquiler, instalación, revisión, envíos, pagos, choques y casos de seguridad muestran **un único botón contextual** que abre WhatsApp con el tema, la pregunta y los datos ya compartidos escritos. Se quitó el botón duplicado, se limita cada respuesta visible a una burbuja corta y la IA remota queda apagada solo para el chat público (`respuestasRemotasEnChat:false`) para que no vuelva a reemplazarla por un texto enorme. El resumen de conversaciones del CRM puede seguir usando la Edge Function.
- [x] Acciones dentro del chat: reservar horario o fechas desde la web como opción secundaria, guardar caso/consulta en CRM y continuar por WhatsApp cuando hace falta asesor. El formulario final crea la reserva real, sin intentar cambiar una solicitud pública desde el navegador.
- [x] Interruptor del CRM inteligente en `js/data.js` → `CONFIG.crm.guardarSolicitudes=false` mientras no esté corrida la tabla `crm_leads`.
- [x] **IA activada**: `CONFIG.chat.iaActiva=true`, `guardarConversaciones=true`, `crm.guardarSolicitudes=true`. Tablas `conversaciones` y `crm_leads` creadas en Supabase.
- [x] **Chat en TODAS las páginas**: extraído a `js/chat-widget.js` (autocontenido, se auto-inicia). Está en `index.html`, `servicios.html`, `terminos.html` y `privacidad.html`. La copia vieja en `store.js` quedó como obsoleta (no se llama). Nota: `DB` es `const` (no `window.DB`); el módulo lo referencia directo.
- [ ] **Confirmar la Edge Function del resumen de conversaciones**: `CONFIG.chat.funcion` hoy dice `super-service`, pero notas anteriores mencionan `super-api`. Probar "Resumir" tras iniciar sesión y dejar el nombre real en `js/data.js` antes de redeploy.
- [x] El asistente **guarda en el CRM toda pregunta real** automáticamente (no solo las que piden asesor): se quitó el filtro `needsHuman` en `saveAdvisorLead`. Verificado: inserts a `conversaciones` y `crm_leads` responden HTTP 201.
- [x] Prompt de la IA reescrito para **asesorar, no interrogar** (recomienda tipo de silla por etapa y guía a Productos/test). Marca/logo sin "Center"; menú dice "Preguntas".
- [ ] **Pendiente del dueño**: redeploy de `super-service` con el código nuevo (prompt mejorado) para que la IA asesore mejor. (Borra filas de prueba: `delete from conversaciones where session_id='test_curl'; delete from crm_leads where id='test_curl_1';`)
- [ ] **Pendiente del dueño**: la llave de **Gemini da 0 cuota gratis** (limit:0, no disponible en su región). Solución: sacar llave gratis en console.groq.com/keys, agregar secret `GROQ_API_KEY` y redeploy de `super-api` con el código nuevo. Mientras tanto el chat usa el asistente local.
- [x] Pruebas automáticas del asistente: `scripts/chat-assistant-check.mjs` y `scripts/chat-widget-check.mjs`; el chequeo general `scripts/site-experience-check.mjs` ya valida que el chat inteligente esté conectado.
- [x] Edge Function `asistente` soporta **Gemini (gratis)** o Claude (de pago): usa `GEMINI_API_KEY` si existe, si no `ANTHROPIC_API_KEY`. Para activar gratis: llave en aistudio.google.com/apikey -> `supabase secrets set GEMINI_API_KEY=...` -> `supabase functions deploy asistente` -> `CONFIG.chat.iaActiva=true`.
- [x] Pestaña "Conversaciones" en el CRM.

**Pago (estructura)**
- [x] Botón "Pagar con tarjeta" (oculto hasta activarlo) + Edge Function `crear-pago`. (Guía: `PAGOS.md`)

**Técnico**
- [x] Animaciones (aparición al scroll, hero, barra de progreso) que respetan "reducir movimiento".
- [x] Responsive (PC / iPhone / Android) + modo claro forzado (`color-scheme: light`).
- [x] Rutas de imágenes relativas → portable a dominio propio sin romperse.
- [x] Scripts de verificación: `scripts/site-experience-check.mjs`, `scripts/admin-crm-check.mjs`, `scripts/crm-data-check.mjs`.
- [x] Documentación para IAs: `AGENTS.md`, `CLAUDE.md`, `ESTADO.md`.

---

## ⬜ PENDIENTE — requiere ACCIÓN/CONTENIDO del dueño

- [ ] **Correr SQL pendientes en Supabase** (pegar y Run):
      `supabase-inventario.sql` (deja las fotos en rutas relativas) y
      `supabase-chat.sql` (tabla de conversaciones) y
      `supabase-crm-atencion.sql` (agenda/casos del CRM inteligente) y
      `supabase-disponibilidad-alquiler.sql` (fechas y horarios que Glenda
      publica para el alquiler).
- [ ] **Activar pago** (BAC/Tilopay): cuenta de comercio → `supabase secrets set …`
      → `supabase functions deploy crear-pago` → `CONFIG.pago.activo=true`. Ver `PAGOS.md`.
- [ ] **Activar IA del chat**: API key de Anthropic → secret → `deploy asistente`. Ver `CHATBOT.md`.
- [x] **Precios reales cargados**: 26 de 27 productos ya tienen precio (queda 1 sin precio y 1 sin foto, ajustables desde el panel).
- [ ] **Corregir fotos mal asignadas**: el .docx ancla imágenes fuera de orden, algunas no son el modelo exacto → ajustar por producto en el CRM.
- [x] **Testimonios reales**: 3 reseñas reales de Google (Ivohne Jensen, Ana María Paredes, Gianfranco Lo Medico) en `js/data.js` → `TESTIMONIOS`.
- [x] **Historia + foto de la fundadora (Emeline Velarde)** y **certificación CPST** visibles en la sección "Quiénes somos" de la portada (30 jul 2026).
- [ ] **Enlace directo de reseña de Google**: en Google Maps → tu negocio → "Escribir una reseña" → copiar el enlace y pegarlo en `CONFIG.googleReviewUrl` (js/data.js). Mientras esté vacío, el botón abre la ficha de Maps.
- [x] **Dirección exacta** del local cargada: PH City Towers, Vía España (a un costado de Taller Rayo Import), Ciudad de Panamá. En `CONFIG.ubicacion` y `CONFIG.mapsQuery` (mapa + Waze).

## ⬜ PENDIENTE — antes de LANZAR al público

- [x] **Asegurar el admin**: hecho. Falta que el dueño corra `supabase-admin.sql`
      para quitarle los permisos a la cuenta vieja `admin@carseatclinic.app`, cuya
      contraseña quedó en el historial público de git.
- [x] **Páginas legales**: `terminos.html` y `privacidad.html` (enlazadas en el footer). ✅
- [x] **SEO + Open Graph**: meta tags + Twitter card + canonical + theme-color en index. ✅
- [x] **Aviso de Search Console "Bloqueada por robots.txt" (14 dic 2026)**: era el
      panel `/admin`, que estaba bloqueado en `robots.txt` y enlazado (oculto) desde
      todas las páginas. Se quitó el bloqueo y el panel ahora lleva `noindex`
      (etiqueta en `admin.html` + cabecera `X-Robots-Tag` en `_headers`). Google
      puede entrar pero no lo muestra. En Search Console puede pasar a decir
      "Excluida por la etiqueta noindex": eso es lo correcto, no es un error.
      ⚠️ No volver a poner `Disallow: /admin` en robots.txt: Google dejaría de ver el noindex.
- [x] **Dominio + hosting (30 jul 2026)**: publicado en **Cloudflare Pages** conectado al repo (cada push actualiza el sitio solo) y con el dominio propio **https://carseatclinic.com.pa** activo y con HTTPS. `www.` también resuelve al mismo sitio.
- [x] **Correo con dominio (11 sep 2026)**: resuelto con **Zoho Mail** (plan Mail
      Lite, renueva 31/07/2027), no con Cloudflare Email Routing. El DNS del
      dominio vive en Cloudflare y ya tiene todo publicado: MX a Zoho
      (`mx`, `mx2`, `mx3`), SPF (`include:zohomail.com`), DKIM (selector
      `zmail`) y DMARC (`p=none`, reportes a `gerencia@`). Buzones creados:
      **gerencia@** (superadministradora, Emeline), **info@** —la que publica el
      sitio—, **servicios@**, **ventas@** y **contabilidad@**.
      El **nombre del remitente** de `gerencia@` decía "Luis Lasso" (quedó así de
      cuando se creó la cuenta): se corrigió a **Car Seat Clinic Center** en Zoho
      Mail → Configuración → Enviar correo como → Nombre para mostrar. Ese nombre
      NO se toca desde el código ni desde la consola de admin: es un ajuste de
      cada buzón. Si algún día se envía desde `info@`, `ventas@`, `servicios@` o
      `contabilidad@`, hay que revisarles el mismo campo.
- [ ] **Analítica** (Google Analytics o Meta Pixel).

## ⬜ MEJORAS opcionales (cuando haya tiempo)

- [ ] Blog / más recursos de seguridad (contenido educativo).
- [x] Reserva de citas con calendario visual y guardado en CRM/WhatsApp.
- [ ] Categoría "Juguetes/Regalos" (hoy los kits están como "Accesorio").
- [x] Pop-up del newsletter menos intrusivo (16s y no sale sobre ventanas abiertas). ✅
- [ ] Feed de Instagram embebido.

---

## 🛠️ Notas para quien continúe

- **Todo lo editable** del negocio está en `js/data.js` (CONFIG, SERVICIOS, TESTIMONIOS, IMAGENES_CATEGORIA, pago, wazeUrl).
- **Chat actual:** funciona con respuestas inteligentes locales aunque la IA externa no esté activa. Para activar IA real: correr `supabase-chat.sql`, desplegar `supabase/functions/asistente`, guardar `ANTHROPIC_API_KEY` en Supabase y cambiar `CONFIG.chat.iaActiva=true` / `guardarConversaciones=true`.
- **Cambios de datos/tablas en Supabase** se entregan como `.sql` para que el dueño los pegue (la IA no puede ejecutarlos).
- **Probar siempre en incógnito** (la caché del navegador es agresiva con el JS/CSS).
- **Al terminar:** `git add . && git commit && git push` y **actualizar este archivo**.
