# faxi · Protocolo de trabajo eficiente en tokens

Escrito el 6-dic-2026. Objetivo: trabajar más horas con el mismo plan Claude Pro, sin perder calidad,
sin gastar más dinero y sin borrar nada.

**Regla de este documento:** cada cifra está medida en esta máquina o citada de la documentación
oficial de Anthropic. Donde no medí, lo digo. No hay porcentajes de ahorro inventados.

Fuentes oficiales consultadas (6-dic-2026):
`code.claude.com/docs/en/costs` · `code.claude.com/docs/en/prompt-caching`

---

## PARTE 1 · Diagnóstico

### Cómo se gasta realmente el plan

De la documentación oficial, y es la base de todo lo demás:

> "Claude Code envía tu conversación completa con cada petición, y cada vez que Claude usa
> herramientas envía otra petición con ese lote de resultados. Con caché de prompts, Claude Code
> vuelve a leer ese historial a la tarifa de tokens en caché, así que **una pregunta de una línea en
> una sesión que ha estado abierta todo el día sigue consumiendo por toda la conversación**."

O sea, el consumo no depende de lo que usted escribe. Depende de **cuánto hay acumulado en la
sesión** y de **cuántas peticiones se hacen**. Cada llamada a una herramienta es otra petición con
todo el historial encima. Una sesión de 8 horas con 300 llamadas a herramientas cuesta mucho más que
300 preguntas sueltas en sesiones cortas, aunque el trabajo sea el mismo.

### Hallazgo principal: 31 plugins instalados, 30 sin usar

Medido en `/root/.claude.json` (contador `pluginUsage` de Claude Code):

| Plugin | Veces usado |
|---|---|
| `superpowers` | 2 |
| **los otros 30** | **0** |

Cada plugin instalado mete en el **prompt del sistema**, en **todas y cada una** de las peticiones:
el listado de sus skills (nombre + descripción), las instrucciones de sus servidores MCP, y los
nombres de sus herramientas.

Lo que pude medir de las carpetas en disco:

| Plugin | Skills | Coste del listado, por petición | ¿Sirve para faxi? |
|---|---|---|---|
| `small-business` | 44 | ≈8,856 tokens | No |
| `sales` | 36 | ≈3,268 tokens | No |
| `expo` | 24 | ≈3,026 tokens | **Sí** (apps móviles) |
| `superpowers` | 15 | ≈676 tokens | Sí |
| `engineering` | 10 | ≈871 tokens | Quizá |
| `data` | 10 | ≈871 tokens | No |
| `finance` | 8 | ≈682 tokens | No |
| `marketing` | 8 | ≈682 tokens | No |
| `design` | 7 | ≈575 tokens | No |
| `activecampaign` | 6 | ≈336 tokens | No (además está roto) |
| `desktop-commander` | 6 | ≈489 tokens | No |
| `seo-audit` | 5 | ≈1,053 tokens | No |
| `supabase` + `supabase-expert` | 2 + 1 | ≈136 tokens | Sí, pero **están duplicados** |
| `cowork-plugin-management` | 2 | ≈136 tokens | No |
| `ai-video-editor` | 2 | ≈170 tokens | No |
| `caveman`, `omniout`, `postiz`, `oh-my-android`, `claude-code-setup` | 1 cada uno | ≈400 tokens | No (`oh-my-android` está roto) |

**Total medido: 191 skills ≈ 22,800 tokens en cada petición.**

Ese número es un **piso, no el total**: en disco hay 307 archivos `SKILL.md` y solo 191 están en la
estructura que pude contar. Los otros 116 (entre ellos `twilio-developer-kit`, que solo él tiene
unas 50 skills) viven en otra disposición y no los sumé. El coste real por petición es mayor.

A eso hay que sumarle unos 40 servidores MCP conectados o intentando conectarse (Canva, Vercel,
HubSpot, Linear, Notion, Shopify, QuickBooks, Figma, PostHog, Resend, NoMac, Gmail, Drive, Sheets,
Calendar...). La documentación aclara que **sus esquemas completos no se cargan** —van diferidos—
pero **sus instrucciones de servidor y los nombres de sus herramientas sí entran en cada petición**.
Eso en esta sesión son varios miles de tokens más que no pude medir con precisión desde disco.

### Lo que NO es el problema (y por eso no lo voy a tocar)

Tres cosas que esperaba encontrar mal y están bien. Lo digo para que no gastemos esfuerzo ahí:

1. **`CLAUDE.md` está correcto.** Mide 4,086 bytes, unas 40 líneas, ≈1,000 tokens. La guía oficial
   dice "procura mantener CLAUDE.md por debajo de 200 líneas". Ya cumple. Moverlo a skills ahorraría
   unos cientos de tokens: ruido al lado de los 22,800 de los plugins.
2. **La caché ya está en su mejor configuración posible, sola.** La documentación dice que en una
   suscripción Claude, dentro del uso incluido del plan, la conversación principal recibe
   automáticamente la TTL de **una hora** (frente a 5 minutos con API key). No hay nada que
   configurar. `promptCacheTtl` y `CLAUDE_CODE_PROMPT_CACHE_TTL` existen, pero tocarlos aquí no
   mejoraría nada.
3. **El código de la app ya estaba optimizado** donde importaba (los *session tokens* de Google
   Places, el *debounce* de la búsqueda, la caché de rutas de 6 h). Esto ya se verificó el 2-dic.

---

## PARTE 2 · Soluciones, por impacto

### Nº 1 · Desinstalar los plugins que no se usan · impacto ALTO · riesgo BAJO

**Ahorro: más de 22,800 tokens en cada petición.** Es la única medida cuyo efecto puedo demostrar
con un número medido.

Qué conservar: `expo`, `supabase` (uno de los dos), `twilio-developer-kit`, `github`, `superpowers`,
`playwright`, `claude-api`.

Qué quitar: `small-business`, `sales`, `marketing`, `finance`, `design`, `data`, `activecampaign`,
`postiz`, `seo-audit`, `ai-video-editor`, `caveman`, `desktop-commander`, `oh-my-android`,
`omniout`, `vectorlab-ux-skills`, `mattpocock-skills`, `cowork-plugin-management`,
`claude-code-setup`, `supabase-expert` (duplica a `supabase`), y los MCP de `engineering`
(Asana, Atlassian, Datadog, PagerDuty) si no los usa.

**Cómo:** en el menú `/plugin` de Claude Code. **Esto lo tiene que hacer usted: yo no puedo.** Están
configurados en su cuenta de claude.ai, no en este contenedor.

**Detalle que importa:** hágalo **al principio de una sesión, no en medio.** La documentación dice
que activar o desactivar un plugin que trae servidores MCP invalida la caché, y la siguiente petición
reprocesa todo el historial a tarifa completa. Al empezar una sesión no hay historial, así que no
cuesta nada.

Desinstalar un plugin **no borra código ni funcionalidad de faxi**. Los plugins son herramientas de
Claude Code; el proyecto no depende de ninguno. Y se pueden reinstalar cuando haga falta.

---

### Nº 2 · `/clear` entre tareas distintas · impacto ALTO · riesgo NULO

De la documentación: **"`/clear` no cuesta nada"**, mientras que `/compact` sí envía una petición
real que lee toda la conversación que va a resumir.

Esta es la medida más rentable del día a día y no requiere configurar nada:

- Al cambiar de tema (de la base de datos a Google Play, de Play a gastos): `/rename` para
  bautizar la sesión, luego `/clear`. Si después la necesita, `/resume`.
- **Nunca** arrastre una sesión de 8 horas por costumbre. Cada pregunta nueva paga por todo lo
  anterior.
- Si se fue por un camino equivocado, `/rewind` en vez de `/compact`: rewind vuelve a un prefijo
  que **ya está en caché**; compact construye uno nuevo.

Esto reemplaza el hábito que hemos tenido en esta sesión, que lleva abierta varios días y se ha
comprimido varias veces.

---

### Nº 3 · El modelo correcto, elegido al empezar · impacto ALTO · riesgo BAJO

De la documentación: "Sonnet maneja bien la mayoría de las tareas de programación y cuesta menos que
Opus. Reserve Opus para decisiones arquitectónicas complejas o razonamiento de varios pasos."

Reparto para faxi:

| Trabajo | Modelo |
|---|---|
| Escribir y arreglar código, migraciones, pantallas | **Sonnet** |
| Planificar, decidir arquitectura, auditorías, diagnósticos como este | **Opus** |
| Leer archivos, buscar, resumir salidas largas (subagentes) | **Haiku** (`model: haiku` en la config del subagente) |

**Crítico para la caché:** elija el modelo **al principio de la sesión**. Cada modelo tiene su propia
caché; cambiar con `/model` en medio hace que la siguiente petición lea **todo** el historial sin un
solo acierto de caché. Lo mismo hace el ajuste `opusplan`: cada entrada y salida del modo plan es un
cambio de modelo.

**Excepción buena:** el **nivel de esfuerzo** sí se puede cambiar en medio. La documentación dice que
con una suscripción Claude, en Opus 5.5, Sonnet 5.5 y Haiku 5.5, cambiar el esfuerzo **mantiene la
caché**. Así que `/effort low` o `/effort medium` para trabajo rutinario es un ahorro gratis: el
pensamiento extendido se factura como tokens de salida y "el presupuesto por defecto puede ser de
decenas de miles de tokens por petición".

---

### Nº 4 · Subagentes para todo lo verboso · impacto MEDIO-ALTO · riesgo BAJO

Correr tests, leer logs, buscar en documentación: eso llena el contexto principal de basura que
después se paga en **todas** las peticiones siguientes. Un subagente se lo queda en su propio
contexto y solo devuelve el resumen.

Dos advertencias honestas:
- Las peticiones del subagente **también consumen su plan.** No es gratis: es que no contamina.
- Los subagentes quedan fuera de la TTL de una hora: reciben 5 minutos. Para un subagente largo,
  `subagentPromptCacheTtl` o `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` aceptan `1h`.

**Y una que es casi una trampa:** los *agent teams* usan, según la documentación, "aproximadamente
7 veces más tokens que una sesión normal" cuando los compañeros corren en modo plan. **No los use.**
Están desactivados por defecto; que sigan así.

---

### Nº 5 · No romper la caché · impacto MEDIO · riesgo NULO

Lista oficial de lo que **invalida** la caché y hace que la siguiente petición reprocese todo:

cambiar de modelo · cambiar el esfuerzo (salvo la excepción de arriba) · encender o apagar el modo
rápido · conectar o quitar un servidor MCP · activar o desactivar un plugin con MCP · denegar una
herramienta completa · **compactar** · acumular muchas imágenes · actualizar Claude Code.

Lista oficial de lo que **no** la rompe, y que por tanto es gratis hacer en medio del trabajo:

editar archivos del repositorio · editar `CLAUDE.md` · cambiar el modo de permisos · cambiar el
estilo de salida · invocar skills y comandos · `/recap` · `/rewind` · lanzar un subagente.

Dato que conviene saber: **la caché se enfría por inactividad.** Su primer mensaje después de una
pausa de más de una hora reprocesa el contexto completo a tarifa de entrada normal. Si va a dejar la
computadora, es mejor cerrar la sesión con `/clear` que dejarla abierta y volver mañana a la misma.

---

### Nº 6 · Prompts específicos y modo plan · impacto MEDIO · riesgo NULO

De la documentación: "Peticiones vagas como 'mejora este código' disparan un escaneo amplio.
Peticiones específicas como 'añade validación de entrada a la función de login en auth.ts' dejan a
Claude trabajar con el mínimo de lecturas de archivos."

Y para trabajo grande: modo plan (Shift+Tab) antes de implementar. El modo plan **no rompe la
caché** —sus instrucciones se añaden como mensajes— y evita el gasto de rehacer trabajo mal
encaminado, que es el desperdicio más caro de todos.

---

### Nº 7 · Gasto de fondo mientras usted no está · impacto BAJO-MEDIO · riesgo NULO

Cosas que consumen su plan con la sesión **inactiva**, y cómo apagarlas:

| Qué | Cómo se apaga |
|---|---|
| Tareas programadas de sesión (`/loop`) | Pararlas. Cada disparo envía el contexto completo |
| Avisos de comandos en segundo plano | Pararlos desde `/tasks` |
| Mensajes entre sesiones | `crossSessionInbound` en `hold` |
| Revisiones de objetivos | `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` en `0` |
| Compactación en reposo | `idleCompaction` en `false` |
| Sugerencias de prompt | Apagarlas en el modo interactivo |

En esta sesión hemos usado varias veces `send_later` para revisar PRs. Eso está bien cuando hay algo
que vigilar; cada disparo envía el contexto completo, así que conviene cancelarlo cuando ya no hay
nada que esperar.

---

### Nº 8 · `markitdown` para leer documentos · impacto MEDIO-ALTO · riesgo BAJO

**El problema.** Cuando Claude lee un PDF de forma nativa, lo lee como **imágenes de página**, y una
imagen cuesta muchísimos más tokens que el mismo texto. Y hay formatos que no puede abrir en
absoluto: `.docx`, `.pptx`, `.xlsx`, `.msg`, audio, video.

**La solución.** `markitdown` (Microsoft, MIT, gratis, corre local) convierte el archivo a Markdown
primero, y Claude lee el texto. Ya está instalado y completo en el entorno; el *setup script* lo
rehace en cada sesión nueva.

```bash
markitdown archivo.pdf 2>/dev/null          # SIEMPRE con 2>/dev/null
markitdown archivo.docx 2>/dev/null > /tmp/x.md
```

**El `2>/dev/null` no es opcional.** Medido el 7-dic: un PDF de 12 páginas escupió ~200 líneas de
avisos `FontBBox` por stderr. Sin redirigir, esos avisos se comen el contexto que vienes a ahorrar.

**Cuánto ahorra, medido** (7-dic-2026, sobre
`Guia-3-herramientas-menos-tokens-Claude-Code.pdf`, 12 páginas A4, 1.6 MB):

| Cómo se lee | Tokens |
|---|---|
| Nativo, como imágenes de página | ~27,800 |
| Convertido con `markitdown` | **~6,700** |

**Unas 4 veces menos.** Las dos cifras son **calculadas, no facturadas**: el Markdown por
caracteres÷4, y la imagen por la fórmula documentada de Anthropic (ancho×alto)÷750, con el lado
largo reescalado a 1568 px. Sirven para comparar, no como factura.

**Cuándo usarlo:** cualquier PDF de más de 2-3 páginas, y **siempre** para `.docx`, `.pptx`,
`.xlsx`, `.msg` y audio. Para un PDF de una página con gráficos o un diseño que importa, mejor
nativo: markitdown da el texto, no lo que se ve.

**Formatos:** PDF · docx · pptx · xlsx · xls · csv · json · xml · HTML · epub · ipynb · zip · RSS ·
.msg de Outlook · audio y video (wav, mp3, m4a, mp4).

#### Dos advertencias que hay que respetar

**1 · La transcripción de audio manda el audio a Google.** Está en el código instalado,
`markitdown/converters/_transcribe_audio.py:51` → `recognizer.recognize_google(audio)`. Es la API
gratis de Google Web Speech: sin clave y sin costo, pero **el audio sale de la máquina**.

> **Regla:** solo material **público** (un TikTok, un video de YouTube, un podcast). **Nunca** una
> grabación de un cliente o un conductor, una llamada, ni nada con cédulas, licencias o antidoping.
> Para eso, no se transcribe.

**2 · Por el camino de markitdown, el audio se transcribe como si fuera inglés.**
`_transcribe_audio.py` no le pasa `language` a `recognize_google`, así que usa el default `en-US` y
el audio dominicano sale mal. Para español hay que llamar a la librería directamente:

```bash
# audio en español dominicano (respetando la regla de arriba)
ffmpeg -nostdin -loglevel error -i ENTRADA.mp4 -ac 1 -ar 16000 /tmp/a.wav -y
python3 -c "
import speech_recognition as sr
r = sr.Recognizer()
with sr.AudioFile('/tmp/a.wav') as f: a = r.record(f)
print(r.recognize_google(a, language='es-DO'))"
```

**Lo que NO se hizo, a propósito: no se instaló `markitdown-mcp`.** Un servidor MCP mete
definiciones de herramientas en el contexto de **cada** petición, y conectar o quitar un servidor
MCP **invalida la caché de prompt**: las dos cosas son lo contrario de lo que busca este documento.
El CLI cuesta **cero** contexto — se llama cuando hace falta y el resto del tiempo no pesa nada.

## PARTE 3 · Qué reduce el consumo del plan y qué solo reduce el contexto

Su pregunta nº 12, que es la más fina de todas. La respuesta de la documentación:

**En Claude Code casi no hay diferencia, porque el contexto se reenvía completo en cada petición.**
Reducir el contexto **sí** reduce el consumo del plan. Pero no todo por igual:

| Medida | ¿Baja el consumo del plan? | Por qué |
|---|---|---|
| Quitar plugins sin usar | **Sí, mucho** | Sale del prompt del sistema, que viaja en todas las peticiones |
| `/clear` entre tareas | **Sí, mucho** | El historial deja de reenviarse, y `/clear` en sí no cuesta nada |
| Sonnet en vez de Opus | **Sí** | Tarifa por token más baja |
| Bajar el esfuerzo | **Sí** | El pensamiento se factura como tokens de salida |
| Subagentes para salida verbosa | **Sí, indirectamente** | Esa basura no se reenvía en cada petición futura; pero el subagente consume aparte |
| No romper la caché | **Sí** | Un fallo de caché reprocesa todo a tarifa completa en vez de a tarifa de caché |
| `/compact` | **Parcialmente** | Baja el consumo futuro, pero la compactación en sí es una petición grande |
| Sesiones cortas | **Sí** | Menos historial acumulado por petición |

Lo que **solo** reduce el tamaño del contexto sin ahorro proporcional: nada de esta lista. En Claude
Code el contexto *es* el consumo. La excepción es la caché: los tokens en caché se facturan a tarifa
reducida, así que 100,000 tokens cacheados cuestan bastante menos que 100,000 frescos. Por eso
"mantener la caché caliente" y "mantener el contexto pequeño" son dos ahorros distintos y hay que
hacer los dos.

---

## PARTE 4 · Memoria permanente entre conversaciones

Ya existe y funciona; solo hay que formalizar la regla. Estos archivos son la memoria del proyecto:

| Archivo | Qué guarda |
|---|---|
| `CLAUDE.md` | Las reglas que no se negocian. Se carga solo en cada sesión |
| `docs/ESTADO.md` | Dónde estamos: estado de cada app, decisiones tomadas, qué falta |
| `docs/GASTOS.md` + `docs/PLAN_GASTOS.md` | El dinero |
| `docs/EQUIPO.md` | Quién decide qué |
| `docs/LANZAMIENTO.md`, `docs/PENDIENTES_PRODUCCION.md` | El plan de lanzamiento |
| `supabase/migrations/` + `supabase/tests/` | La verdad sobre la base de datos |

**La regla, de ahora en adelante:**

1. Toda decisión, hallazgo o número verificado se escribe en el archivo que le toca **y se commitea**
   en el momento. Lo que solo vive en el chat se pierde cuando la sesión se cierra.
2. Una sesión nueva empieza así: **"Lee `docs/ESTADO.md` y sigue desde ahí."** No hay que
   reconstruir el contexto preguntando: cuesta tokens y sale mal.
3. Las credenciales **no** van en estos archivos (ya pasó una vez: un commit fue bloqueado por
   contener el teléfono y el código del conductor demo). Van en `.env`, y los documentos solo dicen
   dónde están.
4. `docs/ESTADO.md` se poda. Es un tablero del presente, no un diario. Lo histórico, a git.

Con esto, cerrar una sesión y abrir otra no pierde nada, y abrir una nueva es más barato que seguir
arrastrando la vieja.

---

## PARTE 5 · Protocolo permanente

**Al empezar cada sesión**
1. Elegir modelo: Sonnet para construir, Opus para planear. No cambiarlo después.
2. Elegir esfuerzo: `/effort medium` para trabajo normal. (Se puede cambiar luego sin coste.)
3. Una tarea por sesión. `/rename` para poder volver.
4. Si hay que tocar plugins o MCP, hacerlo **ahora**, antes de que haya historial.

**Durante**
5. Pedir cosas concretas, con nombre de archivo y de función.
6. Modo plan para trabajo grande; Escape en cuanto el rumbo se vea mal.
7. Lo verboso (tests, logs, documentación), a un subagente.
8. Escribir las decisiones en los documentos y commitear.

**Al terminar una tarea**
9. `/clear` antes de cambiar de tema. No `/compact` por costumbre.
10. Cancelar las tareas programadas que ya no vigilan nada.
11. Si se va por horas, cerrar la sesión en vez de dejarla abierta y fría.

**Una vez por semana**
12. `/usage`, leer las recomendaciones y aplicarlas.
13. `/plugin`: desinstalar lo que se instaló "por probar" y no se usó.

---

## PARTE 6 · Cómo medir, antes y después

No hace falta inventar nada ni instalar nada: Claude Code ya lo trae, y es gratis.

### `/usage` — la herramienta clave

En un plan Pro, además del gasto de la sesión, muestra:

- **Atribución:** qué porcentaje de su consumo reciente se debe a cada **skill, subagente, plugin y
  servidor MCP**, uno por uno. Esto es exactamente la medición que pedía, y no depende de que usted
  me crea a mí.
- **Recomendaciones:** una fila por cada comportamiento responsable de **10% o más** de su consumo,
  con el cambio sugerido. Ejemplo de la documentación: `25%  Trim ~/code/api/CLAUDE.md · 49k tokens
  per request`.
- **Atajo `f`:** si el pie dice algo como `f to fix 2 of 3`, pulsando `f` Claude Code aplica las
  recomendaciones que puede aplicar solo.
- **`d` / `w`:** cambiar entre las últimas 24 horas y los últimos 7 días.
- **`Prompt cache (main)`:** peticiones, qué porcentaje de los tokens de entrada vinieron de caché,
  cuántos fallos hubo, la causa probable del último fallo, y si la caché está caliente ahora.

Cuidado con una cosa: las cifras se calculan del historial local **de esta máquina**, así que el uso
desde otros dispositivos o desde claude.ai no cuenta.

### Los otros tres

- **`/context`** — qué está ocupando el contexto ahora mismo. Es con lo que se comprueba, después de
  desinstalar los plugins, que de verdad salieron.
- **`/insights`** — informe HTML sobre **cómo** trabaja usted: peticiones mal entendidas, puntos de
  fricción. Se guarda en `~/.claude/usage-data/report.html`. Ojo: el análisis **consume tokens**.
- **El contador al lado del spinner** — cuenta aproximada de la salida del turno actual.

### Medición antes / después

| Momento | Qué anotar |
|---|---|
| **Antes** | `/usage` con `w` (7 días): el reparto por plugin y por MCP, y el porcentaje de entrada desde caché. `/context`: tokens del prompt del sistema |
| **Cambio** | Desinstalar los plugins, en una sesión nueva |
| **Después, el mismo día** | `/context` otra vez: el prompt del sistema tiene que haber bajado. Esto se ve enseguida |
| **Después, a los 7 días** | `/usage` con `w`: comparar. Es el único número que dice si de verdad alcanza para más horas |

El `/context` de antes y después es la prueba inmediata. El `/usage` a los 7 días es la prueba real.
Si a los 7 días no bajó, lo escribimos aquí y buscamos otra cosa, sin maquillar el resultado.

---

## Lo que falta decidir

| Acción | Quién | Estado |
|---|---|---|
| Desinstalar los ~19 plugins sin usar desde `/plugin` | **El dueño** (yo no tengo acceso) | Pendiente |
| Anotar el `/usage` de 7 días antes de tocar nada | El dueño | Pendiente |
| Mover el bloque "Estado" de `CLAUDE.md` a `docs/ESTADO.md` | Yo, con aprobación | Opcional, impacto bajo |
| Elegir Sonnet por defecto y Opus solo para planear | El dueño | Pendiente |
