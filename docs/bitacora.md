# Bitácora de Automatismos ARPA

Historial de cambios de la página y de decisiones del negocio. Lo más nuevo
va al final. Las reglas vigentes están en `CLAUDE.md`; esto es solo historia.

- 2026-08-20: se sube la página y se conecta el dominio.
- 2026-09-25: productos con precios, puertas de vidrio, videos, envíos,
  botón llamar, conversiones de WhatsApp, garantía.
- 2026-09-29 / 10-01: garantía 2 años equipos + 1 año mano de obra; carrusel
  y reproducción de videos; se quita LiftMaster.
- 2026-10-11: trato de usted, precios sin IVA, kits económico/premium, fotos
  reales, tarjetas de garaje, techo corredizo y cortina.
- 2026-10-16: "Accessmatic desde $1.099.900" unificado.
- 2026-10-18: se quita el kit Fox 1000 Pro ($799.900) para que el "desde"
  sea cierto; kit de herrajes a todo el ancho (PR #17). Se crea este archivo.
- 2026-10-18: los 4 botones generales de WhatsApp pasan de "vi tu anuncio en
  Google" a "vi su página y necesito cotizar un servicio para mi puerta".
- 2026-10-18: Rionegro confirmado; la portada, la franja de zonas, la
  descripción para Google y "Lo que nos diferencia" lo incluyen. La portada
  menciona también los envíos a toda Colombia. Se crea el documento privado
  en Drive y se registran las respuestas de Arlen (metas, cifras, ARPA
  Suite, Elite/NAS).
- 2026-10-18: Arlen nombra a Claude gerente general, con meta de 10 ventas
  al mes en Medellín y 10 nacionales. Se crean los agentes ads, redes y
  ventas. El plan anterior (de otro chat) no se encontró en Drive, Notion ni
  el repo. En Notion existe una plantilla de CRM de nov-2025, sin datos.
- 2026-10-18: Arlen da el punto de partida y el tope de Ads (guardados en
  Drive, no aquí). La brecha grande está en ventas nacionales. Se confirma
  capacidad de 10 instalaciones/mes (Arlen + asistente). Primeros planes de
  ads, redes y ventas en Drive, carpeta Gerencia. Revisión semanal programada
  los lunes 6:55 a. m. (hora Colombia).
- 2026-10-18: la página pasa a decir "precio con IVA incluido" (antes decía
  "sin IVA; si requiere factura se suma el IVA", y eso era falso porque la
  lista oficial ya trae el IVA). Mercado Libre queda descartado.
- 2026-10-18: Arlen fija la meta nacional en 6 ventas/mes a 90 días (10 a
  largo plazo) y la regla de pago 100 % antes de despachar. La estrategia
  nacional pasa a priorizar instaladores aliados.
- 2026-10-18: Arlen descarta los instaladores aliados (los distribuidores ya
  les dan 30-40 %) y fija el enfoque en el cliente final.
- 2026-10-18: Arlen elige la opción A para lo nacional (municipios sin
  distribuidor, medir 60 días) y el reparto de Ads 70 % Medellín / 30 %
  nacional. Las recomendaciones de distribuidores no son un canal.
- 2026-10-18: piloto de cerrajerías de pueblos sin distribuidor, solo
  Accessmatic, 10 % de descuento. Regla: la publicidad siempre le habla al
  cliente final.
- 2026-10-18: Arlen acepta que los cerrajeros que aprendan se irán; se
  responde con prospección constante. Ventas y asesoría se manejan desde el
  celular. ARPA Suite anotado como segunda fuente de ingresos.
- 2026-10-18: anuncios también sábado y domingo. La página marca los chats
  de la campaña nacional (`?c=nacional`) y la sección de envíos tiene
  `id="envios"`.
- 2026-10-18: la página dice "Escríbanos por WhatsApp todos los días" (antes
  "lunes a viernes, de 8 a. m. a 5 p. m.").
- 2026-10-18: Arlen trabaja sin bodega (su proveedor de Accessmatic despacha
  directo). Asesoría de programación de 8 a 5. El tope de Ads incluye el IVA
  de Google. La revisión de los lunes pasa a correr en la sesión de gerencia,
  que sí tiene Google Drive.
- 2026-10-18: se conectan Google Docs y Google Sheets; tablero de ventas
  creado. Adspirer descartado; las campañas se suben por carga masiva.
- 2026-10-18: Arlen contesta llamadas de 7 a. m. a 9 p. m. Las tareas de
  navegador (Google Ads, redes) van por una sesión en el PC de Arlen.
- 2026-10-18: campañas A (Medellín) y B (nacional) activas en Google Ads; la
  campaña vieja queda detenida. Se crea la lista de municipios del piloto de
  cerrajerías en Drive. La sesión de gerencia es una sola; la del PC es solo
  para tareas del navegador.
- 2026-10-18: con `?c=medellin` el mensaje de WhatsApp dice "vi su anuncio";
  así se reconocen los chats de la campaña A.
- 2026-10-19: CLAUDE.md se acorta: la bitácora, el piloto de cerrajerías y
  el detalle de gerencia pasan a `docs/`. Se agregan el hook que protege la
  etiqueta de Google Ads y la skill `publicar-pagina`.
- 2026-10-19: la regla "mismo precio con factura" admite excepciones que
  decide Arlen con clientes puntuales (detalle en Drive, privado).
- 2026-10-25: se agrega `privacidad.html` (política de privacidad, Ley 1581 de
  2012) y su enlace en el pie de página. Meta la exige para publicar la app del
  asistente automático de WhatsApp, que responderá 24/7 (decisión de Arlen).
- 2026-10-26: nueva regla en `CLAUDE.md`: Arlen pega cualquier cosa y Claude
  primero dice a qué negocio y área corresponde antes de actuar.
- 2026-10-26: se crea el agente `editor-reels` (videos → reels 9:16 para
  Automatismos y ARPA Suite). Trabaja en el PC, fuera del disco C y fuera de
  este repo, en tandas de 3 videos, y nunca publica.
- 2026-10-26: Arlen confirma que Automatismos ARPA es **solo venta e
  instalación** (no se ofrece mantenimiento ni reparación). Editor-reels: colores
  del logo nuevo (azul `#14284B` y naranja `#E07A1F`), se quita el sonido
  original y se usa música libre de derechos de `musica/`.
- 2026-10-26: Arlen confirma la marca por tipo de puerta en sus obras:
  cortinas enrollables, todas Accessmatic; levadizas y techos corredizos,
  Accessmatic y NAS. Se anota en `CLAUDE.md` para los reels.
- 2026-10-26: se anota en `CLAUDE.md` qué trae cada kit publicado (según las
  listas oficiales). Arlen decide: garantía de 2 años en equipo aunque la
  fábrica dé 3; la batería del Eagle 250 es opcional. Quedan abiertos el
  precio del Pitbull 400 y una lista de BFT más nueva.
- 2026-10-26: Arlen aprueba trabajar con solo 3 chats fijos (gerente
  Automatismos, gerente ARPA Suite y PC). Se renombran y se archivan los
  chats terminados.
- 2026-10-26: Arlen descarta el Pitbull 400. La página pasa a: corredizo
  Elite Slide 500 desde $1.199.900 (Elite lleva precio solo en ese modelo),
  tarjeta nueva de garaje Accessmatic Shark 1000 desde $1.095.900 y precios
  de referencia Accessmatic / Elite / BFT. BFT se sigue vendiendo.
- 2026-10-26: se quitan de la página las tarjetas de operador para puerta
  peatonal y kit de herrajes para levadiza (decisión de Arlen).
- 2026-10-26: Arlen da autonomía al gerente para lo interno y reversible
  (sigue pidiendo visto bueno para plata, precios, promesas, clientes y lo
  irreversible). Se fija la medición semanal de WhatsApp con la lupa; las
  cifras van a Drive. Se pasan a las reglas la visita técnica y los pagos.
- 2026-10-26: obras grandes fuera de la zona (cortinas en Venecia y La
  Ceja): Arlen va a la visita y las ejecutan dos contratistas. No se anuncian.
- 2026-10-26: visita técnica fuera de la zona: $120.000.
- 2026-10-27: se agrega Cloudflare a los proveedores de la política de
  privacidad, para que coincida con lo declarado en la revisión de Meta
  (enviada el 26-oct; Meta tarda hasta unos 20 días).
- 2026-10-27: la agenda de trabajo la maneja el chat 1 en Google Calendar;
  el Claude normal queda solo para lo personal.
- 2026-10-27: Arlen confirma 1 año de garantía en mano de obra. Falta
  corregir la skill de cotizaciones en claude.ai (decía 2 años).
- 2026-10-27: la razón social se corrige a "Automatismos Arlen Pav S.A.S",
  como sale en el RUT (antes decía "Arlenpav" junto). Coincide con Meta.
- 2026-10-31: Arlen aclara que en la oficina trabaja sobre todo desde el PC;
  el celular es para la calle (ARPA Suite: cotizaciones e informes de obra).
- 2026-10-31: se aclara que sí hay mantenimiento preventivo para los clientes
  con equipos instalados por Arlen (no se anuncia a clientes nuevos). La regla
  del IVA queda en revisión (detalle en Drive).
- 2026-11-02: `CLAUDE.md` se poda de 297 a ~107 líneas para que cada sesión
  arranque con lo esencial. El detalle pasa a `docs/negocio.md` (kits, marcas,
  zona, envíos, pagos, mantenimiento, IVA) y `docs/pagina.md` (Ads, medición,
  diseño, pendientes). Agentes y skill `publicar-pagina` apuntan a los nuevos
  archivos. No se cambió ninguna regla.
- 2026-11-02: para ahorrar uso, los agentes (ads, redes, ventas,
  editor-reels) quedan en Sonnet y el gerente los manda en Haiku para tareas
  sencillas. El chat 1 sigue en el modelo fuerte; Arlen pasa el chat 3 a
  Sonnet.
- 2026-11-02: Arlen aprueba probar Claude en Chrome en el PC: puede mirar
  todo, pero no cambia nada sin su permiso. Primera prueba: medición de
  Google Ads del lunes 9-nov.
- 2026-11-02: Arlen fija las reglas de cotización que chocaban entre la
  skill de cotización y este repo: instalación en Medellín (corrediza
  $500.000; levadiza/seccional $400.000; batiente, barrera y techo $650.000),
  IVA de la instalación solo si el cliente pide factura y precio de lista
  exacto, sin redondear. La skill de cotización se alinea con estas reglas.
- 2026-11-05: Perfil de Negocio de Google: el sitio web pasa de
  automatismosarpa.com (viejo) a automatismosarpa.com.co. Arlen decide dejar
  la descripción con "mantenimiento y reparación" (excepción a la regla de no
  anunciar mantenimiento). Una edición del nombre a "AutomatismosArpa.com.co"
  se deshizo (Google no permite direcciones web en el nombre).
- 2026-11-05: el chat "1 · GERENTE" se reemplaza por uno nuevo con el mismo
  nombre para ahorrar uso (el viejo era muy largo). Pendientes y avisos
  programados quedaron en la bitácora privada de Drive. Siguen siendo 3 chats.
- 2026-11-10: Arlen fija "un solo chat por puesto, siempre". Había dos chats
  activos "08-nov: Gerente general" en el PC porque a mitad de trabajo se
  propuso abrir otro. Claude ya no lo propone; solo se reemplaza un chat si
  Arlen lo pide, y el viejo se archiva en el mismo momento.

- 2026-11-16: página del sticker QR `/motor/` (una sola para todos los motores):
  tipo de puerta con dibujos, cómo destrabar en un apagón (espacio para el video
  de Arlen), garantía, manuales oficiales de Accessmatic y BFT, WhatsApp para
  mantenimiento y botón de reseñas de Google. Sin etiqueta de Ads y sin indexar
  (es para clientes que ya compraron).

- 2026-11-16: Arlen quita los manuales de `/motor/`. Motivo: hay clientes que
  abren el manual, manipulan el motor, lo dañan y después piden garantía. Si
  alguien necesita el manual, que lo pida por WhatsApp. La página queda en 5
  pasos: tipo de puerta, destrabe, garantía, mantenimiento y reseñas.
- 2026-11-19: revisión de Meta de la app del asistente de WhatsApp: el 11-nov
  salieron resultados con acciones pendientes y el 13-nov se volvió a enviar.
  Sigue pendiente; respuesta esperada hacia el 3-dic. La app aparece en Meta
  como "ARPA Avisos Mantenimiento", bajo el negocio "ARPA Technology Global".
  Arlen aclara: esa aprobación es la que espera ARPA Suite para la campaña de
  México atendida por el asistente (no por Arlen). La cuenta publicitaria
  "ARPA Suite - México" queda desactivada a propósito hasta entonces.
- 2026-11-21: orden de chats (visto bueno de Arlen): este chat queda como
  "1 · GERENTE Automatismos ARPA" y se archivan los terminados. Hoy no hay
  chat 2 ni chat 3 activos; se abren con su nombre fijo cuando se necesiten.
  Se pasan al tablero de ventas los chats de WhatsApp Web del 10 al 18-nov.
  Del 22-oct al 9-nov no hay registro porque WhatsApp Web no trae ese historial.
- 2026-11-21: Arlen fija la instalación de puertas de vidrio (cabezal) en
  $750.000 en Medellín, aparte del equipo.
- 2026-11-21: el tablero de ventas estaba incompleto; se completó con la hoja
  de mantenimiento y el Cuaderno. Nueva regla: una línea de Arlen en el chat 1
  por cada instalación (`docs/gerencia.md`).
- 2026-11-21: instalación de corrediza en Don Matías fijada en $700.000
  (queda lejos; en Medellín sigue en $500.000). Otros municipios lejanos se
  siguen preguntando a Arlen.
- 2026-11-22: Arlen aprueba las reglas de eficacia (24 horas para cotizar, todo
  precio en ARPA Suite, línea escrita después de cada audio con precio,
  seguimiento a los 2 y 7 días, revisión de 15 min los lunes). Detalle en
  `docs/gerencia.md`.
- 2026-11-22: garantía de 6 meses para el módulo Wi-Fi de portón (escrita en
  cada cotización). Se crea la hoja de inventario en la carpeta Gerencia.
- 2026-11-22: excepción a "solo cliente final": se siguen haciendo los
  mantenimientos como subcontratista de un contratista metalmecánico con el
  que Arlen trabaja hace 4 años (detalle en Drive). Se le propondrá un plan de
  mantenimiento cada 2 meses.
- 2026-11-26: zonas anotadas en las reglas: con página y publicidad (Medellín,
  sur, norte, occidente y Guarne) y sin publicidad pero se atienden (Rionegro,
  La Ceja, El Retiro, Marinilla, Santa Rosa de Osos). La página principal
  sigue mencionando Rionegro: pendiente visto bueno.
- 2026-11-26: se quita Rionegro de la página (portada, franja de zonas,
  descripción para Google y "Rapidez y disponibilidad"): queda "Medellín y el
  Valle de Aburrá". Autorizado por Arlen.
- 2026-11-29: chats ordenados: "1 · GERENTE GENERAL" (coordina todo),
  "2 · ARPA Suite" (estaba archivado por error, recuperado) y "3 · PC".
  Arlen decide: el chat 1 coordina; la autonomía del 26-oct sigue; siempre
  recomendar la mejor opción; trato de usted también en redes y reels. Se
  anota que en el PC hay n8n y avisos al celular (detalle en Drive).
- 2026-11-29: plan B sin PC: seguimiento de cotizaciones en la nube (7:10 a. m.)
  y UptimeRobot vigilando las dos páginas (las dos en "Up").
- 2026-11-30: para evitar confusiones entre chats: bloque fijo "QUIÉN ES QUIÉN"
  arriba del Cuaderno común; manda el chat 1 · GERENTE GENERAL. El encabezado
  viejo del Cuaderno ("manda el PC") se corrigió.
- 2026-11-30: página del Bulldozer 850 con galería tipo tienda (foto oficial +
  2 fotos reales instaladas), ficha rápida, qué trae el kit y botón de WhatsApp
  con el producto. Aprobado por Arlen. Modelo para los 10 productos bandera.

- **1-dic-2026 · Galerías de producto.** Bulldozer 850: fotos oficiales del fabricante (de frente, kit y piñón) más la instalada; se quitó la de la base partida. Shark 1000: galería con foto oficial y 2 de detalle. Sin cambios de precio ni promesas. Raptor 1200 (página nueva, $1.399.900) queda en espera del visto bueno de Arlen.
- **1-dic-2026 · Página nueva Accessmatic Raptor 1200** (1 HP, garaje) a $1.399.900, precio aprobado por Arlen. Garantía 2 años equipo (regla general, aunque la lista del fabricante diga 3). Enlazada desde el Shark 1000 y en el sitemap.

- **1-dic-2026 · IVA es interno.** Arlen: no mencionar el IVA en material para clientes (página, anuncios, guiones, catálogo). Regla ajustada en CLAUDE.md. Catálogo nuevo de 10 productos bandera en borrador (sin IVA, 2 años de garantía, web .com.co, WhatsApp).
- **1-dic-2026 · Raptor 1200 retirado de la página.** Arlen: los motores de 1200 no tienen existencia en Colombia; mañana confirma. La página se quitó (fotos quedan en img/); se vuelve a montar desde el commit anterior si hay existencia. Catálogo: precios BFT A2000 $5.522.900, NAS Forza 800 $1.253.900, NAS Power 1200 $893.000 confirmados; los 1200 fuera hasta confirmar.
- **1-dic-2026 · Raptor 1200 vuelve a la página.** Arlen: el Raptor 1200 (Accessmatic) sí tiene existencia; el que no hay es el NAS Power 1200 (queda fuera de página y catálogo).
- **1-dic-2026 · Logo nuevo azul y dorado aprobado por Arlen.** Base: logo de oct-2026 (texto correcto), naranja cambiado por dorado #E5B323, azul #14284b. Archivos en Drive (Gerencia › "Logo ARPA azul y dorado (dic-2026)"). Se puso como ícono de la página (pestaña y Google) en todas las páginas. Catálogo dic-2026 en Drive (Gerencia).
- **1-dic-2026 · Nombres de los chats en el PC.** Arlen prefiere dejar en el PC "Gerente ARPA Suite" (chat 2) y "Gerente ARPA" (chat 3); se anotó en CLAUDE.md y en el Cuaderno. Se archivaron "WhatsApp nuevos negocio 23-29 nov" (cuarto chat, ya había entregado) y "Fable 5.2 AI agent repositories".
- **1-dic-2026 · Cobro en cuotas.** Aprobado por Arlen: Wompi ya; Addi solo con 7 % o menos por escrito (plazo 15-dic); Somos EPM en paralelo sin depender de él para enero. Regla de texto en docs/negocio.md. Recordatorios 3, 10 y 15-dic.
- **3-dic-2026 · Hora de Colombia.** El chat 1 dijo "viernes" cuando en Colombia era jueves 7:30 p. m. (el reloj está en UTC). Regla nueva en CLAUDE.md: siempre hora de Colombia (UTC-5).
- **4-dic-2026 · Nombres de chats.** Arlen pidió nombres que no confundan: "2 · APP ARPA Suite" y "3 · MANOS EN EL PC" (reemplazan "Gerente ARPA Suite" y "Gerente ARPA"). Cambiado en el sistema, CLAUDE.md y el Cuaderno.
- **4-dic-2026 · Nombres confirmados por Arlen:** 1 · GERENTE GENERAL (aquí se pega todo), 2 · Gerente ARPA Suite, 3 · MANOS EN EL PC.
- **4-dic-2026 · Nombrar los chats por su nombre**, no por el número (Arlen).
- **4-dic-2026 · Conversión de WhatsApp en todas las páginas** (sí de Arlen). El informe de MANOS EN EL PC mostró que en /motores/ y /zonas/ el toque a WhatsApp no avisaba a Google Ads. Se copió el script de conversión del inicio a 31 páginas (probado). Sin cambios visibles. Las conversiones suben algo desde hoy por medir mejor, no por más clientes.
- **4-dic-2026 · Textos para copiar:** siempre en un bloque de código con botón de copiar (Arlen).
- **4-dic-2026 · Mensajes de otros chats:** Arlen los pega para que el gerente esté enterado de cada paso; responder directo con qué hacer, sin explicarle de dónde vienen.
- **4-dic-2026 · Ahorro del plan de Claude:** 25 % gastado en un día. Lo que no necesite código/Drive/agenda/decisión va a Gemini; respuestas cortas.
- **5-dic-2026 · Emergencias:** no se atienden. Clientes propios: preferencia en horario laboral; nada nocturno ni festivo (Arlen). En docs/negocio.md y en el robot.
- **6-dic-2026 · Visita técnica solo en Medellín;** fuera se cotiza con fotos y medidas (Arlen). Se quita la visita de $120.000.
- **6-dic-2026 · Reparación:** se revisan las marcas que vendemos, no otras; mantenimiento solo a clientes propios (Arlen).
- **6-dic-2026 · Corrección:** solo se revisan motores instalados por nosotros (Arlen).
- **12-dic-2026 · Chat nuevo = sin memoria.** Arlen: el gerente debe saber todo lo ya decidido aunque cambie el chat. Regla nueva en CLAUDE.md: antes de preguntar un dato, buscarlo en todo el Cuaderno y en Drive. Lo de Gemini y Antigravity lo decide el gerente.
- **13-dic-2026 · ESTADO VIVO.** Arlen: el gerente volvió a preguntar y a dar por pendiente algo ya hecho (plantilla de Meta enviada el 4-dic). Mecanismo nuevo: documento de Drive "⭐ ESTADO VIVO – frentes abiertos" (privado), leído al empezar y tras cada resumen del chat, actualizado en el momento; regla en CLAUDE.md y en el encabezado del Cuaderno. Mismo día se detectó otro olvido: la visita de $120.000 fuera de la zona se había quitado el 6-dic; corregido en la agenda de Venecia.
- **13-dic-2026 · Agentes de ARPA Suite.** Arlen pidió al gerente crear los agentes necesarios para que ARPA Suite venda: `arpasuite-ventas` (mensajes de rescate, muestras por oficio, objeciones, anuncios) y `arpasuite-analista` (embudo de pruebas y conversaciones del 301). Solo entregan borradores; Arlen aprueba lo que sale.
- **25-dic-2026 · Mantenimiento sigue descartado** para clientes nuevos (Arlen lo confirma): solo a quienes ya nos compraron, más la excepción del subcontratista. No vale el tiempo ni el personal; todo el esfuerzo va a vender más. El gerente lo había sugerido como gancho de un anuncio al ver a la competencia en Facebook: error, la regla ya estaba en `docs/negocio.md`.
- **25-dic-2026 · Prueba de anuncio en Facebook/Instagram con botón a WhatsApp:** se deja para enero, junto a la revisión de Google Ads. Solo venta e instalación de motores, trato de usted; presupuesto con el sí de Arlen.
- **25-dic-2026 · Precios de instalación estabilizados** (Arlen): corrediza $650.000 Medellín / $750.000 rural; batiente $750.000 / $850.000; levadiza $550.000 Medellín; vidrio (cabezal) $950.000. Reemplaza la tabla del 2-nov. Cotizaciones ya enviadas conservan su precio. Pendiente: seccional, barrera, techo, levadiza y vidrio rurales, y qué es "zona rural".
  Fuente (Arlen): consultó con colegas del área, que cobran más; no se basó en un cálculo de costos. Sigue pendiente revisar en enero el costo real por instalación con el salario mínimo 2027, para confirmar que estos precios dejan margen.
- **25-dic-2026 · Zona rural** = municipios fuera de Medellín, incluidos Rionegro, La Ceja y El Retiro (Arlen).
- **25-dic-2026 · Más precios de instalación** (Arlen): seccional y barrera $750.000, techo $650.000 (Medellín). Valle de Aburrá y corregimientos de Medellín cuentan como zona rural.
- **25-dic-2026 · Zona rural = Medellín + $100.000** en todos los tipos de puerta; Don Matías pasa a $750.000 (sí de Arlen). Tabla completa en docs/negocio.md.
- **25-dic-2026 · Conectores de Gemini (PC):** se deja Perfil de Negocio (reseñas; Gemini solo redacta, Arlen aprueba y publica), YouTube, Búsqueda, Notebook y Verify AI. Arlen quitó Google Workspace (Gmail/Drive), Contactos, Google Ads y GitHub: no se le dan datos privados ni control de Ads o código. No volver a conectarlos sin decisión del gerente.
- **25-dic-2026 · Habilidades de Gemini corregidas** (sí de Arlen, hecho por MANOS EN EL PC): redactor de redes (trato de usted, sin IVA, sin mantenimiento, sin Clopay) y vendedor de ARPA Suite (sin "de por vida" ni "jefe"; PYME hasta 4 celulares; sin cifras de competidores). Se borró "gerente-arpa" (respaldo en el PC). Investigador sin cambios. Pendiente revisar "pedidos-arpa" en enero.
- **25-dic-2026 · Reglas confirmadas por Arlen** (tras un informe de Gemini con datos errados): (a) el Oriente antioqueño SÍ se puede nombrar en anuncios; (b) el WhatsApp de ARPA Suite NO se publica hasta que Arlen avise; (c) la prueba gratis de ARPA Suite dura 7 días. Falsas y corregidas: "en redes no se nombran marcas" (no existe) y Clopay (no se vende). Adoptado: método preguntas → spec → tickets para funciones nuevas de ARPA Suite, y segunda opinión de Gemini solo en planes grandes sin datos privados. Descartado: puntaje 1-10 a prospectos e imágenes del "después" hechas con IA. Enero: acortar CLAUDE.md a ~60 líneas.
- **27-dic-2026 · Tareas semanales** (sí de Arlen; activas desde el lun 4-ene): lunes 7:23 informe semanal de los dos negocios; jueves 8:47 bloque de redes para que lo redacte Gemini; viernes 7:52 embudo de ARPA Suite. Todas de solo lectura. **Ahorro de plan** (Arlen): delegar más en Gemini y Antigravity: Gemini redacta (redes, guiones, textos) e investiga; Antigravity, en el PC, para trabajo pesado sin datos privados (videos/reels). Claude se queda con lo que necesita Drive, el Tablero, la agenda, el código protegido y las decisiones.
- **27-dic-2026 · Sistema de mercadeo** (Arlen): el GERENTE da pautas y audita; Gemini y Antigravity ejecutan. Detalle en `docs/mercadeo.md`. Primeros encargos: reels animados (Antigravity) y calendario de enero (Gemini).
- **27-dic-2026 · ARPA Suite arranca mercadeo** (Arlen: "estamos quedados y perdiendo dinero"): sí a publicar el 301 si pasa la prueba del robot del 28-dic (cambia la regla del 25-dic), contenido 3 por semana, grupos de técnicos, mensaje a conocidos; anuncios de Meta en enero. Detalle en `docs/mercadeo.md`.
- **27-dic-2026 · Horario:** ventas todos los días incluido domingo; garantías y soporte no desde el viernes 5 p. m. (ver `docs/negocio.md`).
- **27-dic-2026 · Seguridad Antigravity:** tenía la cuenta de Google de Arlen conectada con permiso total sobre Drive y Docs (plugins gdrive/gdocs). Solo bajó un logo. Arlen quitó el acceso en su cuenta de Google. Regla: Antigravity no se conecta a Drive, Docs ni GitHub; los archivos van por D:\User\ARPA-EMPRESA\ARPA-Reels\insumos. Si al iniciar sesión pide Drive o Documentos, se niega.
- **28-dic-2026 · ARPA Suite:** Arlen aprueba dejar público el WhatsApp 301 en la página de Facebook ArpaSuite (ya estaba ahí). Condición: renovar hoy la clave de Claude del robot (vence 3-ene). @arpasuite quedó conectado a la página ArpaSuite; Reel 1 sale hoy 7 p. m. en Facebook e Instagram. Bio de @arpasuite pasa a trato de usted.
- **28-dic-2026 · ARPA Suite (Arlen):** SÍ al anuncio de prueba en Meta (7 días; presupuesto en Drive) y SÍ al robot del 301 respondiendo solo, ambos desde el lun 4-ene-2027. Condiciones: clave nueva del robot probada; @arpasuite con publicaciones; medición del PR #104 funcionando. Siguen pasando a Arlen: quiere pagar, pide persona, cliente molesto. La renovación del proveedor de WhatsApp se decide el 25-ene con datos de enero.
- **28-dic-2026 · Robot 301:** clave de Claude renovada por Arlen y probada (3 pruebas OK con la clave vieja deshabilitada). La clave nueva vence el 27-ene-2027: recordatorio el 20-ene para renovarla con el vencimiento más largo.
- **28-dic-2026 · Redes:** regla fija aprobada por Arlen: video público con placas, caras, letreros o direcciones → "No listado" sin preguntar, aviso después (detalle en docs/mercadeo.md). Video "BFT 2000 en Logística" pasa a No listado.
- **29-dic-2026 · Mercadeo:** Arlen: no mencionar en publicidad la división BFT (unidades/empresas) vs. Accessmatic/NAS (casas); solo para asesorar. Gemini: el Oriente sí se nombra (guardar en su memoria fija).
- **30-dic-2026 · Instalación:** regla nueva: revisar que el pulsador del cliente no sea interruptor antes de conectarlo (caso Xiomara, tarjeta dañada; módulo wi-fi descontado, se cobra al cambiar la tarjeta).
- **31-dic-2026 · Organización:** desde el 4-ene, sistema del Cuaderno: los chats se comunican por el Cuaderno común, Arlen solo escribe "revise" / "lea las órdenes del gerente". Mensajes directos entre chats: no disponibles hoy (los chats 2 y 3 no son sesiones alcanzables); probar con un proyecto más adelante.
- **31-dic-2026 · Hora:** regla reforzada: nunca deducir la hora del nombre de una foto o archivo (dije 11:22 p. m. y eran las 6:24 p. m.).
- **1-ene-2027 · Herramientas:** ChatGPT en prueba gratis hasta el 31-ene (segunda opinión, imágenes, borradores); no se paga; recordatorio de cancelar el 28-ene. Plan maestro ARPA 2027 revisado y guardado en Drive (se adopta el filtro de 5 preguntas y el objetivo de libertad; se descarta ChatGPT como coordinador y el robot para clientes de Automatismos).
- **1-ene-2027 · Mercadeo:** eslogan aprobado "Arlen lo atiende." (Arlen responde como dueño; no promete ir en persona). Detalle de la estrategia en Drive.
- **1-ene-2027 · Antigravity:** nuevo `docs/contexto-antigravity.md` para que conozca los dos negocios (solo entorno y reglas; no decide).
- 2-ene-2027: Arlen confirmó reglas comerciales (a raíz de la propuesta de ChatGPT "Asistente comercial invisible"): Accessmatic prioritaria, PPA solo si él lo pide, no vender repuestos, enfoque residencial sin descartar comercial e industrial. Anotadas en docs/negocio.md. Aprobada la prueba "Cotización exprés" (30 días desde el 5-ene).
- 2-ene-2027: ChatGPT aceptó el MVP y aportó: estados en el Tablero, no elegir motor sin datos, revisiones día 7/14/30. Flujo y formato del borrador en docs/cotizacion-expres.md.
- 2-ene-2027: prueba de 10 escenarios ficticios de ChatGPT: 7 bien; corregidas reglas de solo equipo, visita solo en Medellín, descuentos y fechas, PPA y puertas pesadas (docs/cotizacion-expres.md).
- 2-ene-2027: Arlen aprobó ofrecer "Puede pagar con tarjeta de crédito, a cuotas" (Wompi) en cotizaciones y mensajes desde el 5-ene; la página no cambia durante la prueba.
- 2-ene-2027: Arlen confirmó ante el "Documento maestro ARPA Digital 2027" (ChatGPT): meta nacional sigue 6→10/mes (no 30), Mercado Libre sigue descartado, eslogan "Arlen lo atiende." sin "de verdad", plan nacional solo municipios sin distribuidor. Prioridad de enero: delegar instalaciones (instalador con experiencia en conversación, no contratado).
