# PLAN — Oficina virtual de agentes IA (multi-negocio)

> Estado: **BORRADOR PARA APROBACIÓN**. No se ha escrito código ni instalado nada.
> Fecha: 2026-11-28. Requisitos de APIs investigados hoy. Lo marcado **[sin verificar]** debe confirmarse en la página oficial antes de gastar dinero.

---

## 1. Decisiones clave (resumen)

| Tema | Decisión propuesta | Por qué |
|---|---|---|
| Lenguaje | **Python 3.12+** | Buen soporte en Windows, SDK oficial de Claude, ecosistema de imágenes (Pillow). |
| Base de datos | **SQLite** (un archivo) + **FTS5** para buscar lecciones | Viene con Python. Sin servidor, cero mantenimiento. Alcanza de sobra para 1 usuario. |
| Configuración | **YAML** (perfiles de negocio y plantillas de agentes) | Se edita a mano. Agregar un negocio o un agente = copiar una carpeta o un archivo. |
| Modelo de IA | **Claude** (Anthropic API), con medición de costo en cada llamada | Ver la sección 9 para elegir el modelo. |
| Panel | **FastAPI + plantillas HTML + HTMX**, solo en `127.0.0.1` | Liviano, sin compilación de frontend, sin login (es local y de un solo usuario). |
| Bandeja de chats | **Reutilizar tu Chatwoot** (recomendado) | Ya recibe WhatsApp Cloud, Instagram y Messenger. Ver la sección 6. |
| Mensajería con clientes | Solo **WhatsApp Cloud API oficial** (vía Chatwoot) | Nunca automatización no oficial. |
| Afiches | **Composición con plantillas (Pillow)**: paleta, logo y tipografías del perfil, más el copy de Claude | Costo $0, resultado predecible y validable (se verifica que no haya precios). Generar imágenes con IA queda como opción (sección 9). |

---

## 2. Arquitectura

```
                    ┌──────────────── PC Windows (carpeta excluida del congelador) ───────────────┐
                    │                                                                              │
  Tú ◄── panel ───► │  Panel "oficina virtual" (FastAPI, 127.0.0.1:8000)                           │
   (navegador)      │      │  aprobar / rechazar / editar · CRM · informes · fichas XP             │
                    │      ▼                                                                       │
                    │  ESPACIO COMPARTIDO (SQLite: oficina.db)                                     │
                    │   tablero de tareas · canal entre agentes · memoria por negocio · CRM        │
                    │   historial de decisiones · lecciones · eventos XP · libro de costos         │
                    │      ▲                                                                       │
                    │  SUPERVISOR (programador de horarios + guardián de topes y calidad)          │
                    │      │ crea tareas según el horario de cada plantilla                        │
                    │      ▼                                                                       │
                    │  MOTOR GENÉRICO DE AGENTES (un solo código para todos)                       │
                    │   plantilla YAML + perfil del negocio + lecciones relevantes → Claude         │
                    │   → solo usa las herramientas permitidas → resultado → aprobación o acción    │
                    │      │                                                                       │
                    │  HERRAMIENTAS (lista cerrada, cada una con su "impacto")                     │
                    │   web_buscar · leer_web · places · disenar_afiche · meta_publicar ·          │
                    │   tiktok_publicar · chatwoot_leer/sugerir/enviar · crm_* · metricas_*        │
                    └──────┬──────────────┬───────────────┬───────────────┬────────────────────────┘
                           │ (salida HTTPS; la PC no necesita puertos abiertos)
                   Anthropic API   Meta Graph API   TikTok API   Google Places   Tu Chatwoot (VPS)
                                                                                   ▲
                                                               WhatsApp Cloud / IG DM / Messenger
```

**Motor genérico.** Todos los agentes usan el mismo código. Lo que cambia es la plantilla. En cada tarea el motor:
1. Carga la plantilla del agente y el perfil del negocio.
2. Recupera sus 5–8 lecciones más relevantes.
3. Arma el prompt.
4. Llama a Claude dándole solo las herramientas permitidas.
5. Valida la salida con las reglas duras.
6. Según el nivel de autonomía, encola el resultado para tu aprobación o lo ejecuta.
7. Registra costo, decisión y reflexión ("qué haría distinto").

**Comunicación entre agentes.** Usa un modelo de pizarra (blackboard) sobre SQLite:
- **Tablero (`tareas`):** id, negocio, agente, tipo, estado (`pendiente → en_curso → en_aprobacion → aprobada/rechazada → hecha/fallida`), entrada, salida y una referencia a la tarea padre.
- **Canal (`mensajes`):** de, para, hilo y texto. Aquí corre el debate (propuesta → crítica → mejora, como máximo 2 rondas, contadas por el motor y no por el modelo).
- No hay colas externas ni microservicios: es un solo proceso, simple de mantener.

**Autonomía por acción.** Cada herramienta declara su `impacto`: `interno` o `publico_externo`. El nivel de autonomía de cada par (agente, negocio) decide qué pasa:

| Nivel | Interno (analizar, redactar, guardar) | Público/externo (publicar, enviar, contactar) |
|---|---|---|
| 1 (por defecto) | Requiere tu aprobación | Requiere tu aprobación |
| 2 | Automático | Requiere tu aprobación |
| 3 | Automático | Automático **dentro de límites** (máximo por día, horario, presupuesto) |

Reglas fijas que **ningún nivel levanta**:
- Ningún mensaje a un prospecto sale sin tu aprobación.
- Nunca se muestran precios en afiches.
- Nunca se inventan precios, plazos ni descuentos.
- El tope diario de gasto pausa todo.

---

## 3. Carpetas

```
my-team/
├── .env.example            # nombres de variables, sin valores
├── .gitignore              # .env, datos/, salidas/, logs/
├── pyproject.toml
├── README.md
├── config/
│   ├── sistema.yaml        # tope diario, zona horaria, modo simulación, rutas
│   ├── niveles.yaml        # umbrales de XP 1-10 y qué desbloquea cada nivel
│   ├── xp_reglas.yaml      # fórmulas de XP por rol (editables)
│   └── rubrica_jurado.yaml # criterios, pesos y umbrales del jurado
├── negocios/
│   ├── _plantilla/         # copiar esta carpeta para un negocio nuevo
│   │   ├── perfil.yaml       # marca, paleta, tipografías, tono, público, canales
│   │   ├── catalogo.yaml     # productos y paquetes (precios solo para uso interno, nunca en afiches)
│   │   ├── faq.yaml          # preguntas frecuentes y horarios
│   │   ├── reglas_atencion.yaml # qué se deriva, qué está prohibido decir
│   │   ├── fechas.yaml       # fechas comerciales relevantes
│   │   ├── competidores.yaml # competidores conocidos (URLs públicas)
│   │   └── assets/           # logo, fuentes, fondos
│   └── andes-web/          # primer perfil
├── habilidades/            # copia fija de "marketing-skills" v2.11.0 (licencia MIT, con su LICENSE)
│   ├── marketing-skills/   # SKILL.md + references/ originales, sin modificar
│   └── adaptaciones/       # notas en español por habilidad: qué aplica y qué NO a tu negocio
├── agentes/
│   ├── _plantilla.yaml     # copiar para crear un agente nuevo
│   ├── analista-tendencias.yaml
│   ├── analista-competencia.yaml
│   ├── analista-fechas.yaml
│   ├── jurado.yaml
│   ├── disenador.yaml
│   ├── publicador.yaml
│   ├── atencion.yaml
│   ├── analista-negocio.yaml
│   ├── buscador-clientes.yaml
│   └── supervisor.yaml
├── oficina/                # código (paquete Python)
│   ├── nucleo/             # motor, cargador YAML, cliente LLM con medición, presupuesto, validadores
│   ├── espacio/            # db, tablero, canal, memoria, crm, decisiones
│   ├── herramientas/       # web, places, diseno, meta, tiktok, chatwoot, crm, metricas
│   ├── flujos/             # marketing (analistas→debate→jurado→diseño→publicación), atención, prospección, informe
│   ├── aprendizaje/        # lecciones, xp, niveles, propuestas de autonomía
│   ├── panel/              # FastAPI + templates + static (htmx.js y chart.js copiados localmente)
│   └── cli.py              # comandos: oficina ciclo-marketing, oficina panel, oficina run...
├── tests/                  # pytest, con conectores simulados
└── datos/                  # (no va a git) oficina.db, salidas/afiches, logs
```

**Plantilla de agente (`agentes/_plantilla.yaml`):**
```yaml
id: analista-tendencias
nombre: "Vale – Tendencias"
rol: analista_mercado            # define qué reglas de XP aplican
objetivo: >
  Detectar tendencias en redes de Perú/Latam útiles para el negocio
  y proponer 2 ideas de campaña con fuente citada.
instrucciones: |                 # el "cerebro" del agente, en texto libre
  ...
herramientas: [web_buscar, leer_web, memoria_leer, tablero_publicar]
habilidades: [social, content-strategy, marketing-ideas]   # conocimiento experto que se carga en su prompt
horario: "0 8 * * 1,3,5"         # cron: lun/mié/vie 8:00 (hora Lima)
negocios: ["*"]                  # o lista de negocios
autonomia_por_defecto: 1
limites: {tareas_por_dia: 2, costo_max_usd_por_tarea: 0.50}
metricas_xp: [tasa_aprobacion_ideas, rendimiento_ideas_aprobadas]
reporta_a: supervisor
modelo: por_defecto
```
Crear un agente nuevo = copiar el archivo y cambiar los campos. Solo se puede usar una herramienta que ya exista en el registro; si nombras una que no existe, el sistema avisa al arrancar.

**Negocio nuevo** = copiar `negocios/_plantilla/` y llenarla. Las tablas guardan `negocio_id` y los agentes con `negocios: ["*"]` lo atienden automáticamente, con autonomía 1.

---

## 4. Agentes y flujos

| # | Agente | Qué hace | Salida y aprobación |
|---|---|---|---|
| 1 | **Analistas** (3): tendencias, competencia local, fechas comerciales | Cada uno propone 2 ideas con fuentes (URL). Un dato sin fuente se marca **[sin verificar]**. | Propuestas en el tablero |
| 2 | **Debate** | Cada analista critica las propuestas de los otros y luego mejora la suya. Como máximo 2 rondas. | Hilo visible en el panel |
| 3 | **Jurado** | Aplica `rubrica_jurado.yaml`: encaje con la marca, costo, esfuerzo, potencial de ventas y riesgo, del 1 al 5 con pesos. Decide APROBADA / RECHAZADA / A MEJORAR con una justificación de 3 líneas. | Las aprobadas por el jurado **igual pasan por ti** |
| 4 | **Diseñador** | Copy en español peruano más un afiche en 1080×1080, 1080×1350 y 1080×1920, con plantillas de marca. Un **validador bloquea** cualquier precio (S/, soles, $, montos). | Cola de aprobación |
| 5 | **Publicador** | 1080×1350 y 1080×1080 al feed de IG y a la página de FB. 1080×1920 a Historias de IG y a TikTok. Estados de WhatsApp: deja el archivo listo y te avisa (no hay API oficial). | Primero en **simulación**; luego TikTok en modo privado (ver 7) |
| 6 | **Atención** | Lee chats nuevos en Chatwoot. Responde **solo** con datos del perfil (catálogo, paquetes, FAQ, horarios). Califica necesidad, presupuesto y urgencia. Deriva ventas listas, quejas, pedidos fuera del catálogo y dudas que no sabe responder. | Fase F6: **sugiere** la respuesta como nota privada en Chatwoot y en el panel; **tú envías** |
| 7 | **Analista de negocio** | Cada semana cruza conversaciones, ventas registradas, métricas de las publicaciones y clientes nuevos. Entrega: qué funciona, qué no y 3 acciones. | Informe en el panel |
| 8 | **Buscador de clientes** | Usa Google Places para descubrir candidatos y revisa su web o redes públicas. Arma la lista en el CRM con el motivo de interés y redacta un primer mensaje personalizado. | **Siempre** pasa por tu aprobación. Tú envías (ver 8) |
| 9 | **Supervisor** | Programa horarios, vigila errores, costo y calidad, depura lecciones, calcula XP y propone cambios de autonomía. Manda un resumen diario. | Resumen diario en el panel |

**Ventas registradas:** las detectan y registran los agentes, con evidencia de la conversación. Se confirman solas si no las objetas en 72 h (ver la sección 14.8).

**Guardas de Atención:**
- La salida es estructurada: `{respuesta, fuentes_usadas[], derivar, motivo, calificacion{...}}`.
- Un validador revisa la salida: si menciona precios, plazos o descuentos que no están textualmente en el perfil, o si no cita una fuente, **la deriva**.
- Fuera de la ventana de 24 h solo propone plantillas aprobadas de WhatsApp.
- Chatwoot ya maneja la ventana y las plantillas.

---

## 5. Memoria, lecciones y XP

**Tablas principales:** `lecciones`, `eventos_xp`, `niveles_agente`, `autonomia` (agente × negocio), `propuestas_autonomia`, `aprobaciones`, `costos`, `crm_prospectos`, `no_contactar`.

**Lecciones (aprendizaje real por memoria):**
- **Fuentes de lecciones:**
  - Lo que apruebas o rechazas, con tu motivo.
  - Tus ediciones: se guarda la diferencia entre el original y tu versión.
  - Métricas reales de las publicaciones.
  - Respuestas que terminaron en venta registrada.
  - La reflexión de 1–2 líneas que escribe el agente al terminar cada tarea, que entra como *candidata*.
- **Antes de cada tarea**, el agente busca con FTS5 sus lecciones (y las del negocio) relevantes para la tarea. Las ordena por relevancia × peso × recencia y toma las 5–8 mejores.
- **Depuración diaria:** el supervisor revisa las candidatas.
  - Promueve las útiles, sobre todo las que tienen evidencia (una aprobación o una métrica).
  - Fusiona duplicados: primero detecta similitud con FTS y luego confirma con Claude.
  - Borra las triviales.
  - Las lecciones que nacen de tus correcciones pesan más.
- **Cada lección guarda** texto, agente, negocio, origen, `evidencia_ref` (qué aprobación o métrica la respalda), peso, veces usada y fecha.

**XP: solo resultados medibles y con evidencia.**
- Cada evento de XP guarda `fuente_ref`: el id de la aprobación, el id del insight de Meta o TikTok, o el id del CRM.
- **Si falta el dato, no se inserta el evento.** Así cada punto se puede auditar desde la ficha del agente.
- La XP se calcula **cada semana por tasas**, no por cantidad. Fórmulas iniciales (editables en `xp_reglas.yaml`):

| Rol | XP semanal |
|---|---|
| Analistas / Jurado | 40 × % de ideas aprobadas por ti (mínimo 3 evaluadas, si no, 0) + 10 por idea aprobada que superó la mediana de interacción del negocio (con tope). Jurado: 40 × % de coincidencia entre su veredicto y el tuyo + bono por rendimiento real. |
| Diseñador | 50 × % de afiches aprobados **sin edición** (mínimo 3) |
| Publicador | Puntos según la variación de alcance, interacciones y seguidores frente a la semana anterior (Insights de Meta y TikTok). Sin datos de la API, 0. |
| Atención | 30 × % resueltas sin derivar (que no reabrieron en 72 h) + 15 por venta cerrada atribuida − 20 por queja |
| Buscador | 10 por prospecto que respondió + 40 por prospecto convertido en cliente (marcado por ti en el CRM) |
| Analista de negocio | 25 por recomendación que marcaste "apliqué" y cuya métrica objetivo mejoró en 2–4 semanas |

**Niveles 1–10.** Umbrales de ejemplo: 0 / 100 / 250 / 450 / 700 / 1000 / 1400 / 1900 / 2500 / 3200 XP.
- Cada nivel desbloquea más capacidad: más tareas por día, tareas más complejas (por ejemplo, campañas de varias piezas o informes mensuales), más lecciones en contexto y mayor tope de costo por tarea.
- **Nunca desbloquea autonomía por sí solo.**

**Propuestas de autonomía:**
- **Para subir:** el agente alcanza el umbral de nivel del rol y tiene una tasa de aprobación ≥ 85 % en sus últimas 20 piezas. El supervisor crea una propuesta y tú la apruebas o rechazas en el panel.
- **Para bajar:** la tasa cae por debajo del 60 % o recibe 2 quejas en una semana. El supervisor propone bajar el nivel.
- El cambio solo se aplica cuando tú haces clic.

**Panel de progreso:**
- Ficha por agente: nivel, barra de XP, gráfico semanal (Chart.js), sus 5 mejores lecciones e historial de aciertos y errores con enlace a la evidencia.
- Ranking del equipo.

---

## 6. Chatwoot: evaluación

**Recomendación: reutilizarlo como bandeja.**

Ventajas:
- Ya soporta oficialmente las bandejas de WhatsApp Cloud API, Instagram (ahora con Instagram Business Login) y Facebook Messenger.
- Recibe los webhooks de Meta en tu servidor, así que **tu PC no necesita exponerse a internet ni usar un túnel**. El sistema local **consulta la API REST de Chatwoot** cada 30–60 s.
- En modo "sugiere": escribe la respuesta como **nota privada**. Tú la ves en Chatwoot o en el panel y la envías con un clic.
- En autonomía mayor: envía por la API de Chatwoot, que aplica la ventana de 24 h y las plantillas aprobadas.
- No hay que construir ni mantener tres integraciones de mensajería con Meta, y conservas el historial y la interfaz móvil de Chatwoot.

Límites:
- Si la PC está apagada, no hay sugerencias. Los mensajes quedan en Chatwoot y se atienden al prender. A futuro, el sistema podría correr en el mismo VPS, pero eso no está en esta lista.
- Necesito la versión de tu Chatwoot y saber qué bandejas tiene conectadas.
- Para el agente necesito un **token de acceso de API** de un usuario o agente bot. Va en `.env`.

**Alternativa** (no recomendada): conectar directo a la WhatsApp Cloud API y a Messenger/IG. Exige un endpoint HTTPS público (túnel) y duplica lo que Chatwoot ya hace.

---

## 7. Cuentas y permisos que debes tramitar

### Meta (Instagram, Facebook, WhatsApp)
1. **Meta Business portfolio** (Business Manager) con tu página de FB e IG.
2. La cuenta de **Instagram debe ser profesional de tipo Business**. Creator no permite publicar Historias por API.
3. **App de Meta** (developers.facebook.com) tipo *Business*.
   - **Basta el acceso Standard** porque solo administras tus propias cuentas y tienes rol en la app. **No hace falta App Review ni verificación del negocio** para publicar en tus cuentas.
   - Permisos para publicar e insights: `instagram_business_basic`, `instagram_business_content_publish`, `instagram_manage_insights` [sin verificar el nombre exacto], `pages_show_list`, `pages_manage_posts`, `pages_read_engagement`.
   - Permisos para DMs (los usa Chatwoot con su propia app): `instagram_business_manage_messages`, `pages_messaging`, `pages_manage_metadata`.
4. **Token de larga duración** de un usuario de sistema, que va en `.env`.
5. **Límite de publicación de IG:** las páginas de Meta se contradicen (50 o 100 por 24 h). Lo consultaremos con `content_publishing_limit`. Para nuestro uso sobra.
6. **Formatos de IG:** el feed acepta de 4:5 a 1.91:1, así que 1080×1350 y 1080×1080 van al feed. **El 9:16 no entra al feed**, por eso 1080×1920 va a Historias.
7. **Las imágenes deben estar en una URL pública** porque Meta las descarga. Ver la pregunta 3.
8. **WhatsApp Cloud API** (si no lo tienes ya en Chatwoot):
   - Crear la WABA, registrar el número y someter el nombre visible a revisión.
   - Crear un usuario de sistema con token permanente.
   - La verificación del negocio sirve para subir los límites. Arrancas en 250 contactos únicos por 24 h en mensajes iniciados por ti.
   - **Plantillas:** crea 1–2 en el administrador de WhatsApp, por ejemplo de seguimiento (utility).
9. **Estados de WhatsApp:** no hay API oficial. El publicador deja el archivo en `datos/salidas/estados/` y te avisa.

### TikTok
1. Cuenta en **TikTok for Developers** y una app con **Content Posting API** (`video.upload` y `video.publish` [sin verificar los nombres de scope]).
2. La app pide **URL web, Términos y Política de privacidad verificados y visibles** sin abrir menús. Se pueden publicar en el sitio de ANDES WEB.
3. **Sin auditoría:** las publicaciones salen como **privadas (`SELF_ONLY`)** y la cuenta que publica debe ser privada. Esto **sirve como sandbox en F5**.
4. **Auditoría** para publicar en público:
   - Video demo del flujo real y cumplir las Content Sharing Guidelines.
   - Tiempo: días a semanas, sin plazo oficial.
5. Para las fotos hay que **verificar el dominio o prefijo de URL** desde donde TikTok descarga las imágenes (`PULL_FROM_URL`).
6. Alternativa sin auditoría: subir como borrador a tu bandeja de TikTok (`MEDIA_UPLOAD`) y publicar tú desde la app.

### Google
1. Proyecto en **Google Cloud** con **cuenta de facturación**, que es obligatoria.
2. Activar **Places API (New)** y crear una API key restringida a esa API. Va en `.env`.
3. **Fijar cuotas diarias** en Console → Google Maps Platform → Cuotas. Es el tope real, porque los presupuestos de Billing solo avisan.
4. **Importante (términos de uso):**
   - De Places solo se puede **guardar el `place_id` indefinidamente**.
   - Nombre, teléfono, web y rating **no se pueden almacenar en una base propia**.
   - Diseño compatible:
     - El CRM guarda `place_id`, más los datos que obtenemos de la **web o red pública del propio negocio** (con su URL de fuente), más tus notas.
     - Los campos que vienen de Google se **consultan en vivo** al abrir la ficha y no se guardan.
   - Recomiendo que alguien con criterio legal le eche un ojo; yo no soy abogado.
5. **Google Trends** no tiene API pública (está en alfa cerrada). Los analistas usarán búsqueda web con citas.
6. La **Meta Ad Library API** en Perú solo devuelve anuncios políticos, así que no sirve para ver a la competencia.

### Anthropic
- Una cuenta en platform.claude.com con una API key y un **límite de gasto mensual** fijado en la consola. Ese límite es la segunda capa de protección, además del tope diario del sistema.

---

## 8. Buscador de clientes: cumplimiento

- **Fuentes:** solo Places API y las webs o redes públicas del propio negocio (lectura puntual con `leer_web`, respetando robots.txt). Nada de scraping masivo ni de raspar Google Maps, Instagram o directorios.
- **WhatsApp no permite mensajes iniciados por la empresa a quien no dio su consentimiento** (opt-in). Por eso los primeros contactos **no salen por la API**.
- **Flujo de primer contacto:**
  1. El agente redacta el mensaje.
  2. Tú lo apruebas o lo editas.
  3. El panel te da "copiar mensaje" y "abrir chat" para que **lo envíes tú, uno por uno**.
- **Límites anti-spam:** máximo N borradores por día, configurable (10 por defecto), y nunca dos contactos al mismo prospecto en 14 días.
- **Lista `no_contactar`:** si alguien dice "no me escriban", va a la lista y queda bloqueado para siempre.

---

## 9. Costo mensual estimado (USD)

Supuestos:
- 3 ciclos de marketing por semana.
- ~300 mensajes de clientes al mes.
- ~40 prospectos al mes.
- 1 informe semanal y 1 resumen diario.
- Caché de prompts activado (el perfil del negocio se cachea).

| Rubro | Opción A: todo con Claude Opus 5.5 ($4/$20 por M tokens) | Opción B: mixto (Opus para jurado, diseño de copy e informe; Haiku 5.5 a $0.10/$0.50 para atención simple, depuración y resúmenes) |
|---|---|---|
| Ciclos de marketing (~$1 por ciclo con Opus) | $12–18 | $8–12 |
| Atención (~$0.01–0.03 por mensaje) | $5–9 | $1–2 |
| Prospección + redacción | $3–6 | $2–4 |
| Informe semanal + supervisor diario + depuración de lecciones | $8–14 | $3–6 |
| Búsqueda web de Claude (~$10 por cada 1000 búsquedas [sin verificar]) | $2–4 | $2–4 |
| **Subtotal IA** | **~$30–50** | **~$16–28** |
| Afiches (plantillas Pillow) | $0 | $0 |
| Meta Graph API e Insights | $0 | $0 |
| TikTok API | $0 | $0 |
| WhatsApp: respuestas dentro de la ventana de 24 h | $0 hoy. Hay reportes de que Meta empezaría a cobrarlas desde oct-2026 [sin verificar]. Se confirmará con el CSV oficial. | idem |
| WhatsApp: plantillas que tú inicies (utility ~$0.02, marketing ~$0.08 en Perú [sin verificar]) | $0–5 | $0–5 |
| Google Places (solo IDs + ~200 Place Details al mes, dentro del tramo gratis de 1000) | $0 | $0 |
| Chatwoot y hosting | Lo que ya pagas | idem |
| **Total estimado** | **~$30–55 al mes** | **~$16–33 al mes** |

- **Tope diario:** US$5 (confirmado) en `.env` (`TOPE_DIARIO_USD`).
  - Cada llamada a Claude, a una API de imágenes o a Places pasa por un medidor central.
  - Al 80 % del tope, aviso.
  - Al 100 %, el supervisor **pausa todos los agentes** y te avisa. Se reanuda al día siguiente o con tu botón.
- **Imágenes con IA (opcional, se decide después):**
  - (a) Modelo local en tu RTX 5060 de 8 GB (SDXL o FLUX cuantizado): $0 por imagen, pero requiere instalar varios GB.
  - (b) Una API pagada: ~$0.04–0.20 por imagen [sin verificar].
  - Por ahora la propuesta es plantillas de marca, sin IA de imágenes.

---

## 10. Dependencias (cada una justificada)

| Paquete | Para qué | Alternativa descartada |
|---|---|---|
| `anthropic` | SDK oficial de Claude: herramientas, caché y medición de tokens. Trae `httpx`, que reutilizo para Meta, TikTok, Places y Chatwoot. | Peticiones HTTP a mano (más código y más errores) |
| `fastapi` + `uvicorn` | Panel local y endpoints de los botones | Flask (similar). FastAPI valida datos de entrada. |
| `jinja2` | Plantillas HTML del panel | Un framework de frontend, que exigiría Node y compilación |
| `pyyaml` | Leer perfiles y plantillas | JSON (incómodo de editar a mano) |
| `pillow` | Componer afiches en los 3 tamaños | Navegador headless (más pesado) |
| `apscheduler` | Horarios cron de cada agente dentro del proceso | Programador de tareas de Windows (más frágil para muchos horarios) |
| `python-dotenv` | Cargar `.env` | Variables de entorno de Windows (más difícil de mantener) |
| `pytest` (solo para desarrollo) | Pruebas | — |

Archivos estáticos (no son paquetes): `htmx.min.js` y `chart.umd.js`, copiados a `oficina/panel/static/` para que el panel funcione sin internet. Nada más.

---

## 11. Seguridad y credenciales

- Todo secreto va en `.env`. `.env` está en `.gitignore` y se publica solo `.env.example`, sin valores.
- El logger **enmascara** tokens y claves: se filtran valores de `.env` y patrones de token.
- Hay una prueba automática que falla si encuentra algo con forma de credencial en el repositorio o en los logs.
- El panel escucha **solo en `127.0.0.1`**.
- **El repo MY-TEAM hoy es PÚBLICO.** Recomiendo hacerlo privado (GitHub → Settings → Danger Zone → Change visibility). Si queda público, igual se protege lo sensible:
  - `negocios/*/catalogo.yaml`, que tiene precios internos, va al `.gitignore`. Solo se sube un `catalogo.example.yaml` sin precios.
  - El CRM, las conversaciones, las lecciones y `datos/` **nunca** se suben, porque viven en `datos/oficina.db` (también en `.gitignore`).
  - Una prueba automática bloquea el commit si detecta credenciales o precios en archivos versionados.
- Cada conector tiene `MODO=simulacion|sandbox|real`. Por defecto está en **simulación**. Pasar a `real` exige tu confirmación la primera vez, que queda registrada en el historial de decisiones.

---

## 12. Fases y criterio de "listo"

| Fase | Entregable | Cómo probar |
|---|---|---|
| F1 | Estructura, cargador de plantillas y perfiles con validación, perfil de ANDES WEB, SQLite (tablero, canal, memoria, CRM, decisiones, lecciones, XP, costos), medidor de presupuesto | `oficina validar`, `pytest` |
| F2 | Analistas + debate + jurado, en simulación | `oficina ciclo-marketing --negocio andes-web --simulacion` |
| F3 | Diseñador (3 tamaños, validador sin precios) | Se genera en `datos/salidas/` |
| F4 | Panel con cola de aprobación, debate y botones Aprobar/Rechazar/Editar | `oficina panel` → http://127.0.0.1:8000 |
| F5 | Publicador: simulación → Meta en real con tu OK → TikTok privado | `oficina publicar --id X --modo sandbox` |
| F6 | Atención vía Chatwoot en modo "sugiere" + derivaciones a tu bandeja | Mensaje de prueba a tu número de WhatsApp Business |
| F7 | Buscador + CRM (≥ 10 prospectos con borradores) | `oficina prospectar --negocio andes-web --max 10` |
| F8 | Analista de negocio + supervisor con horarios, resumen diario y pausa por tope | `oficina run` |
| F9 | Lecciones, XP, niveles, propuestas de autonomía, fichas y ranking, más prueba de punta a punta | `pytest -m e2e` |

Al cerrar cada fase entregaré ✅ con lo que quedó listo y 1–3 comandos de prueba. Luego haré commit y push, y **esperaré tu OK**.

**Cómo se trabaja:**
- Yo programo y pruebo en un contenedor en la nube, con conectores simulados, y hago push a tu GitHub.
- Tú haces `git pull` en la carpeta excluida del congelador de tu PC.
- Las pruebas reales (Meta, TikTok, Chatwoot, Places) se hacen en tu PC con tus claves en `.env`. **Yo nunca veo esas claves.**

---

## 13. Habilidades de marketing para el equipo ("marketing-skills")

**Qué son:** 50 guías expertas de marketing (Corey Haines, **licencia MIT**, v2.11.0). Cubren copywriting, redes, ideas, competencia, prospección, creatividades de anuncios, analítica, psicología del consumidor, etc. Son texto (instrucciones y referencias), **no código**. Por eso no agregan dependencias ni costo de instalación.

**Cómo se integran (sin tocar el código central):**
1. Se copian una sola vez a `habilidades/marketing-skills/`, con la versión fijada y su LICENSE para respetar la atribución.
2. Cada plantilla de agente lista sus `habilidades:`. El motor carga el `SKILL.md` de cada una en el prompt del agente, como bloque **cacheado**, y solo agrega una `references/` si la tarea la necesita.
3. **Orden de prioridad**, de mayor a menor:
   - Las reglas duras del sistema (sin precios, sin inventar, sin spam).
   - El perfil del negocio.
   - **Tus lecciones**.
   - La habilidad genérica.

   Si la guía dice algo y tus datos dicen otra cosa, ganan tus datos.
4. Las `adaptaciones/` en español aterrizan cada guía a tu caso. Las guías están pensadas para SaaS en inglés y en EE. UU., y tú vendes servicios por paquetes, por WhatsApp, a emprendedores de Lima. Algunos ejemplos:
   - `cold-email` se usa para mensajes de WhatsApp uno a uno, **sin secuencias automáticas**. Como máximo hay 1 seguimiento, que tú apruebas.
   - Las técnicas de urgencia y escasez solo valen si son reales. Nunca se inventan descuentos ni garantías.
5. Agregar una habilidad a un agente es sumar su nombre en `habilidades:`. Para actualizar la versión basta un comando (`oficina habilidades actualizar`), que te muestra los cambios antes de aplicarlos.

**Asignación propuesta:**

| Agente | Habilidades |
|---|---|
| Analista de tendencias | `social`, `content-strategy`, `marketing-ideas` |
| Analista de competencia | `competitor-profiling`, `customer-research` |
| Analista de fechas comerciales | `events`, `marketing-ideas`, `content-strategy` |
| Debate (fase de crítica) | `marketing-psychology` (opcional: `marketing-council` como "panel de críticos") |
| Jurado | `marketing-psychology` (la rúbrica sigue siendo la tuya) |
| Diseñador | `ad-creative`, `copywriting`, `copy-editing`, `image`, `social` + **diseño** (ver 13.1) |
| Publicador | `social` (formatos y horarios por red) |
| Atención al cliente | `sales-enablement`, solo la parte de manejo de objeciones y **solo con respuestas del perfil** |
| Analista de negocio | `analytics`, `customer-research` |
| Buscador de clientes | `prospecting` (incluye negocios locales y ya prohíbe el scraping de Google Maps), `cold-email` (adaptado) |
| Supervisor | ninguna |

### 13.1 Habilidades de diseño para el Diseñador

Se suman a las de marketing (`ad-creative`, `copywriting`, `copy-editing`, `image`, `social`):

| Habilidad | Licencia | Para qué le sirve al Diseñador |
|---|---|---|
| `canvas-design` | Apache 2.0 | Piezas estáticas (afiches) con una "filosofía de diseño": composición, jerarquía, espacio. **Incluye 81 tipografías con licencia libre (OFL)** que se pueden usar en los afiches sin riesgo legal. |
| `theme-factory` | Apache 2.0 | 10 temas de color y tipografía. Sirven como punto de partida cuando un negocio nuevo aún no tiene paleta. ANDES WEB usa la suya. |
| `frontend-design` | Apache 2.0 | Criterio estético: tipografía, contraste, diseño que no se vea "de plantilla genérica". |
| `web-design` | MIT | Genera una especificación de diseño (`DESIGN.md`) a partir de referencias. Se usa **una vez por negocio** para escribir su guía visual en `negocios/<negocio>/assets/DESIGN.md`, que después lee el Diseñador. |
| `algorithmic-art` | Apache 2.0 | Fondos generativos (patrones, texturas). Usa p5.js, que necesita Node y un navegador. **Queda en la plantilla pero desactivada** hasta que apruebes esa dependencia. Mientras tanto, los fondos se hacen con Pillow. |

**No se agregan, porque no sirven para afiches:**
- `brand-guidelines`: impone la marca de Anthropic, no la tuya.
- Las de `skills-main` (animaciones, gestos, interfaces móviles): son para apps y webs con movimiento, y un afiche es estático.

Si más adelante el Diseñador hace videos o reels, se pueden sumar (por ejemplo, `remotion` para video).

Todas se copian a `habilidades/` con su LICENSE, igual que las de marketing.

**Validación de calidad del afiche (automática, antes de tu cola):**
- Tamaño exacto.
- Contraste de texto legible (WCAG AA).
- Texto dentro de márgenes seguros.
- Logo presente.
- Cero precios.
- Solo colores de la paleta del perfil.

Si algo falla, el Diseñador corrige antes de mostrártelo.

**Excluidas a propósito:**
- `pricing`, `paywalls` y `offers`: empujan a publicar precios, descuentos o garantías, lo que choca con tus reglas.
- `ads`: la publicidad pagada no está en la lista.
- `sms`, `programmatic-seo` y las demás: no aplican.

Cualquiera de ellas se puede activar después en la plantilla.

**Costo:** cada guía pesa ~3–6 mil tokens. Con caché de prompts, la lectura repetida cuesta ~US$0.20 por millón de tokens, lo que suma **~US$2–5 al mes** al total de la sección 9.

**Medición:** el historial de decisiones registra qué habilidades usó cada tarea. Así, el informe semanal puede mostrar si los agentes con una habilidad tienen más aprobaciones. El dato sale de tus aprobaciones, no se supone.

## 14. Decisiones confirmadas (2026-11-28)
1. **Ubicación:** Python no está congelado. El proyecto irá en una carpeta fuera del congelador (por defecto `D:\andes-agentes`, configurable). El código no depende de la ruta.
2. **GitHub:** se usa el repo existente `Carlosmjc2010/MY-TEAM` (**hoy es PÚBLICO**: ver la sección 11).
3. **Imágenes públicas:** se usa el **servidor de Chatwoot**. Las imágenes se suben a una carpeta `/media` que se publica por HTTPS y se borran después de publicar. TikTok exige verificar ese dominio.
4. **Tope diario: US$5.** Aviso al 80 % y pausa total al 100 %.
5. **Modelo:** Claude Opus 5.5 por defecto en todos los agentes (opción A, ~US$1–2 por día, dentro del tope). Se cambia por agente con el campo `modelo:` de la plantilla. **Fable queda para más adelante**, cuando ANDES WEB genere ingresos. La opción sugerida será Fable en Jurado, Analista de negocio y Supervisor, por unos +US$5–10 al mes.
6. **Precios en Atención:** envía el catálogo oficial y nunca escribe montos.
7. **Avisos:** al panel y como notificación de Windows.
8. **Registro automático: los agentes registran todo, tú no tienes que anotar nada.** Para que la XP siga siendo real y nadie se califique a sí mismo:
   - **Ventas, clientes nuevos, prospectos que respondieron y recomendaciones aplicadas** los detecta y registra un agente **distinto del que gana la XP**. El analista de negocio y el supervisor revisan las conversaciones de Chatwoot, el CRM y las métricas.
   - **Cada registro lleva evidencia obligatoria**: id de la conversación y frase textual del cliente (por ejemplo, "ya te hice el yape", "confirmo el paquete web"), comprobante enviado, id del insight o del prospecto. **Sin evidencia, no se registra.**
   - Cada registro queda **"detectado"** y se muestra en el panel con su evidencia y un botón **"No es correcto"**.
   - Si no lo objetas en 72 h, pasa a **"confirmado"** y recién entonces suma XP.
   - Si lo objetas, se anula y la equivocación queda como lección del agente que lo detectó.
   - Las quejas se detectan igual y restan XP.
   - Las "recomendaciones aplicadas" se detectan comparando lo recomendado con lo que efectivamente se hizo después (publicaciones, cambios en el perfil o el catálogo). Las "que funcionaron" se miden con la métrica objetivo 2–4 semanas después.
