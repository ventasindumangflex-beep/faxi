# Auditoría · FreeLLMAPI y OmniRoute

> **Qué es esto.** El 6-dic-2026 el dueño pidió añadir dos herramientas que vio en un video, para
> gastar menos tokens. En vez de instalarlas se auditó su código, **solo lectura**, sin ejecutar
> nada: ni `npm install`, ni un script, ni el gateway. Cada afirmación de aquí nombra el archivo y la
> línea de donde sale.
>
> **Veredicto corto:** FreeLLMAPI **no sirve** para este caso (no puede usar la suscripción Claude
> Pro; solo API keys, que se facturan aparte). OmniRoute **sí podría**, en un modo concreto, y es el
> único de los dos que preserva la caché. Pero el ahorro no está medido por nadie y el riesgo no es
> cero. La recomendación está al final.


> **Añadido el 7-dic · de dónde salieron estos dos nombres.** El dueño nunca escribió "FreeLLMAPI"
> ni "OmniRoute": mandó un video sin texto que yo no podía leer, y **deduje** los nombres buscando
> en internet. El 7-dic, ya con transcripción de audio instalada, se intentó leer el video. Resultó
> que **el archivo subido está truncado**: de los 47 s que declara el contenedor solo sobreviven
> **4.3 s**, el gancho de apertura. Lo que se recuperó, por audio y por el texto en pantalla, es:
>
> > «¿Sabías que puedes usar **Claude Code** con más de **1.300 millones de tokens gratis al**…»
>
> Se corta ahí. **El video nunca llega a nombrar ninguna herramienta.** Así que la identificación
> sigue **sin confirmar**: lo de "1,300 millones de tokens gratis" encaja con lo que ofrece
> FreeLLMAPI (juntar los planes gratis de ~34 proveedores), pero eso es parecido, no prueba.
>
> **Qué significa para este informe.** Lo auditado es real y las conclusiones sobre esos dos repos
> se sostienen solas: salen de leer su código, no del video. Lo que no se puede afirmar es que sean
> las herramientas del video. Si el dueño quiere certeza, lo más barato es que mande el enlace de
> TikTok o lo vuelva a subir completo.

## Cómo se auditó

Los dos repos se clonaron en carpetas nuevas y vacías del scratchpad de la sesión, **nunca** dentro
de `/home/user/faxi`. Mis scripts de análisis vivieron en otra carpeta y los paths se pasaron como
argumentos; Python siempre con `-I`. **No se ejecutó ni una línea** de esos repos: todo lo de abajo
sale de leer archivos. Los clones se borraron al terminar; solo queda este informe.

---

## 1 · FreeLLMAPI

`github.com/tashfeenahmed/freellmapi` · 38 MB · 1,012 archivos `.ts`

| Qué | Qué se encontró |
|---|---|
| **¿Es el canónico?** | **No se puede establecer.** Su `package.json` no tiene `repository`, ni `homepage`, ni `license`. El único "canónico" que tengo es la URL desde la que cloné. Hay media docena de repos con el mismo README (`bypanghu`, `Emredost`, `funcodingdev`, `0xzapata`, `devspvt`). |
| **Licencia** | **Ninguna declarada** (`package.json` sin campo `license`). Sin licencia, por defecto son *todos los derechos reservados*: legalmente no es software libre, aunque el código esté público. |
| **Historial** | 50 commits en la ventana que traje, todos entre el 3 y el 6-dic-2026. Autores "Tashfeen" e "Ivașcu Bogdan". Es un proyecto real y activo, no un README copiado. |
| **Scripts de instalación** | **Limpio.** Ningún `preinstall`, `postinstall`, `install`, `prepare` ni `prepublish` en ningún `package.json` (raíz 0 deps, cli 3, client 24, server 13, desktop 3). |
| **Telemetría** | **No se encontró ninguna.** Cada resultado de "analytics" es el panel local del propio proyecto. Ni PostHog, ni Mixpanel, ni Segment, ni Sentry, ni webhook del autor. |
| **Manejo de claves** | **Real, no marketing.** `server/src/lib/file-permissions.ts` pone permisos restrictivos al archivo que guarda "encrypted provider keys, the dashboard password hash, or the master encryption key". `server/src/lib/db-backup.ts:44-46` exige `FREEAPI_DB_BACKUP_KEY` o `ENCRYPTION_KEY` como clave hex de 64 caracteres. |
| **Señal de cuidado** | `server/src/__tests__/providers/anthropic-catalog.test.ts` tiene pruebas que rechazan suplantación de host: `api.anthropic.com.example.org`, `api.anthropic.com@evil.test`, `evil.test/v1?host=api.anthropic.com`. Eso lo escribe alguien que piensa en seguridad. |
| **Qué hace con la caché** | La **detecta y la respeta**. El comentario en `server/src/routes/anthropic.ts:645-651` dice que la normalización de imágenes mantiene los bloques "and any cache_control on them intact". La detección está en las líneas 661-666 y alimenta `cacheControlPrefixLength` (línea 674), que es lo que le dice al compresor **hasta dónde no tocar**. El header `anthropic-beta` se arrastra (línea 207). |
| **¿Puede usar la suscripción Claude Pro?** | **No.** Busqué OAuth, `sk-ant-oat`, *setup token* y suscripción en todo `server/src/providers` y `server/src/services`: no hay nada. Los únicos aciertos de "subscription" son de otros proveedores (Brave Search manda la clave en `X-Subscription-Token`, `server/src/providers/brave.ts:54`). |

### Por qué eso lo descarta

El problema que el dueño quiere resolver es **agotar el plan Claude Pro de US$20**. FreeLLMAPI solo
habla con API keys. Una API key de Anthropic **no es** la suscripción: se factura aparte, por token.
Así que FreeLLMAPI no reduce el consumo del plan — lo **reemplaza** por planes gratis de terceros
(o por una factura nueva). Eso choca de frente con dos restricciones que el dueño puso por escrito:
*"No aumentar mis gastos"* y *"No contratar servicios adicionales"*.

Y sobre los datos: faxi maneja cédulas, licencias y antidoping de conductores, teléfonos y
ubicaciones de pasajeros. Los planes gratis de terceros suelen reservarse el derecho de entrenar con
lo que reciben. Eso choca con *"No comprometer la seguridad"*.

**Veredicto: descartar.** Es un proyecto mejor hecho de lo que esperaba, pero resuelve otro problema.

---

## 2 · OmniRoute

Canónico: **`github.com/cheaper-inference/OmniRoute`** · `omniroute.online` · MIT · v3.8.56
2.5 GB · 16,187 archivos `.ts` · 6,216 commits (28-ago → 6-dic-2026)

> **Ojo con esto:** lo cloné de `diegosouzapw/OmniRoute`, que es **un fork**. El `package.json` del
> propio código apunta a `cheaper-inference/OmniRoute`, y el `postinstall` cita issues de ese repo.
> Si algún día se instala, se instala **del canónico**, no del fork que salió en la búsqueda.

| Qué | Qué se encontró |
|---|---|
| **Licencia** | MIT, declarada en `package.json`. |
| **Historial** | 6,216 commits en tres meses y medio, autor "diegosouzapw" / "Diego Rodrigues de Sa e Souza". Herramienta madura: `.gitleaks.toml`, `.trivyignore`, `.coderabbit.yaml`, `.husky`, `.mergify.yml`, `.size-limit.json`, `.vale.ini`. |
| **Scripts de instalación** | **Sí tiene `postinstall`** → `node scripts/build/postinstall.mjs`, 283 líneas, **legítimo y legible**: copia binarios nativos ya compilados (`better-sqlite3`, `wreq-js`, `sql.js`, `node-machine-id`) del `node_modules` raíz al build standalone, para no tener que recompilar. Cita cinco issues del repo. No descarga nada, no hay `curl \| bash`, no está ofuscado. También un `prepare` que solo corre `husky` si existe. |
| **Dependencias** | **105 de producción + 64 de desarrollo.** Es mucha superficie. No las audité una por una: eso es otra auditoría. |
| **Telemetría** | No encontré phone-home a terceros. Lo que aparece es configuración propia (`compressionRunTelemetry` en `src/types/databaseSettings.ts:72`) y un *feature flag* `CODEBUDDY_TELEMETRY_ENABLED`, apagable. |
| **A dónde puede salir el tráfico** | A **cientos** de proveedores: en `src/shared/constants/providers/` hay URLs de `aihubmix.com`, `agentrouter.org`, `api.airforce`, `1min.ai`, `aihorde.net`, `ai.360.cn`, `aistudio.tencent.ai`… Es el catálogo: sale solo a donde uno configure. Pero el catálogo existe y es enorme. |
| **¿Puede usar la suscripción Claude?** | **Sí, y lo hace con cuidado.** Tiene flujo OAuth de Claude (`src/app/api/oauth/[provider]/[action]/route.ts:921`, `src/shared/components/oauthModal/pasteTokenCopy.ts` para pegar un *setup token*). Y el flag `CLAUDE_OAUTH_SUMMARIZED_THINKING_UNREDACTED` dice literalmente que el beta `redact-thinking-2026-02-12` *"is part of the Claude Code OAuth wire fingerprint, so OAuth requests keep it unchanged"*: es decir, **en modo OAuth no toca la petición**, a propósito. |
| **Modo propio sin terceros** | **Existe.** `.env.selfhost.example` — *"minimal, zero-fee self-host"*, `APP_BIND_HOST=127.0.0.1` (solo loopback), *"No secrets are baked in — OmniRoute never ships credentials"*. Advierte en el propio archivo que exponer el proxy `/v1` sin autenticación en la LAN deja que cualquiera te queme la cuota. |

### La pregunta de la caché, contestada

Era la pregunta que decidía todo, porque la documentación oficial de Anthropic dice que un gateway
que **quita** los marcadores `cache_control` hace que "todo el historial se facture como entrada sin
caché en cada turno" — o sea, **aumentaría** el gasto en vez de bajarlo.

**OmniRoute los preserva.** La frase está en
`src/shared/constants/featureFlags/CLAUDE_CACHE_TAIL_TTL_1H.ts`:

> *"Client-managed (passthrough) cache markers are never changed."*

Ese mismo flag muestra que entiende el tema a fondo: sabe anclar la cola de la conversación para la
caché de Claude, sabe que Vertex se queda en 5 minutos, y avisa de que *"a 1h cache write costs 2x
the input price instead of 1.25x"*. Además mide si la caché acierta
(`src/lib/db/compressionCacheStats.ts`) y el flag `COMPRESSION_CACHE_AUTOMATIC_PREFIX_ESTIMATE`
distingue entre un acierto observado y una estimación — es honesto con sus propios números, que es
más de lo que hacen la mayoría.

### Lo que no pude comprobar, y es importante

**Si la compresión rompe el prefijo de la caché.** La caché de Claude funciona por coincidencia
**exacta de bytes** del prefijo. OmniRoute comprime la salida de herramientas, y comprimir es
reescribir. Busqué código que se salte expresamente la parte ya cacheada (`cachedPrefix`,
`preserveCache`, `skipCompress`) y **no encontré ninguno**. FreeLLMAPI sí lo tiene explícito
(`cacheControlPrefixLength`). Puede que OmniRoute lo resuelva de otra forma que no localicé en 2.5 GB
de código, o puede que comprimir y cachear se peleen entre sí. **No lo sé, y no lo voy a afirmar.**

Eso importa porque es justo donde se decide si ahorra o si gasta más. **No se puede saber sin
medirlo**, y medirlo significa instalarlo.

---

## 3 · Comparación

| | FreeLLMAPI | OmniRoute |
|---|---|---|
| Canónico establecido | **No** | Sí (`cheaper-inference/OmniRoute`) |
| Licencia | **Ninguna** | MIT |
| Scripts de instalación | Ninguno | `postinstall` legítimo (283 líneas, leídas) |
| Telemetría a terceros | No encontrada | No encontrada |
| Dependencias | 0 / 3 / 13 / 24 / 3 | **105 + 64** |
| Preserva `cache_control` | Sí, explícito | **Sí, explícito** |
| Usa la suscripción Claude | **No — solo API keys** | **Sí (OAuth)** |
| Modo sin terceros | No aplica | Sí (`.env.selfhost.example`) |
| **Veredicto** | **Descartar** | **No instalar ahora** (ver abajo) |

---

## 4 · Recomendación

**Descartar FreeLLMAPI.** No puede usar la suscripción; usarlo significa pagar API por token o
mandar los datos de faxi a planes gratis de terceros. Las dos cosas rompen restricciones que el
dueño puso por escrito. Sin licencia declarada, además, no es legalmente reutilizable.

**OmniRoute: no instalarlo ahora, y no por desconfianza.** El código está mejor de lo que esperaba:
preserva la caché a propósito, tiene modo self-host sin terceros, usa la suscripción vía OAuth, y el
`postinstall` es honesto. El problema es otro, y es de orden:

1. **El ahorro no está medido por nadie.** Lo que se sabe de su ahorro sale de su propio README y de
   su propio panel. Nadie de fuera lo ha comprobado, y yo tampoco.
2. **No se puede medir sin instalarlo**, y la pregunta abierta —si comprimir rompe el prefijo de la
   caché— es exactamente la que podría hacer que **gaste más**.
3. **Ya hay un ahorro medido y gratis sin estrenar.** `docs/PROTOCOLO_TOKENS.md` identificó 31
   plugins, 30 sin usar, metiendo 22,800+ tokens en **cada** petición. Eso está medido, no cuesta
   nada, no añade dependencias y no manda datos a ningún sitio. **Hacer eso primero y volver a medir
   con `/usage` es el paso que falta.**
4. **105 dependencias de producción** es superficie nueva en la máquina donde se desarrolla una app
   con documentos de identidad de personas reales. No es una razón para descartarlo, pero sí para no
   instalarlo "a ver qué pasa".

**El orden que recomiendo:**

1. Apagar los *usage credits* (`/usage-credits` → claude.ai → Ajustes → Uso). Es lo único que de
   verdad **garantiza** el tope de US$20. Nada de esta auditoría sustituye ese paso.
2. Anotar el `/usage` de 7 días (tecla `w`). Es la medición "antes".
3. Desinstalar los 19 plugins sin usar, al **empezar** una sesión. Lista en `docs/PROTOCOLO_TOKENS.md`.
4. Trabajar una semana así y volver a mirar `/usage`.
5. **Si después de eso el plan sigue agotándose**, entonces sí vale la pena volver a OmniRoute — del
   repo canónico `cheaper-inference/OmniRoute`, en modo self-host con `REQUIRE_API_KEY=true`, con su
   propio OAuth de Claude y **sin ningún proveedor de terceros configurado**. Y con una medición
   antes/después, porque la pregunta de la compresión sigue abierta.

El paso 5 no es un "no". Es un "no todavía": primero se cobra el ahorro que ya está medido y es
gratis, y así, si se instala, se sabrá qué cambió de verdad.

---

*Auditoría hecha el 6-dic-2026 leyendo código, sin ejecutar nada de los dos repos. Los clones se
borraron; este informe es lo único que quedó.*
