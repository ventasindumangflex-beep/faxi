# faxi · Plan para reducir gastos

Escrito el 2-dic-2026. **Cifras corregidas el 6-dic-2026.** Punto de partida: `docs/GASTOS.md`
(diciembre = **US$70.99**).

> ## ⚠️ Esto dejó de ser opcional · 11-dic-2026
>
> El dueño bajó el techo de **US$100** a **RD$4,000 al mes (~US$63)**. Con eso, los dos recortes de
> este documento **son obligatorios**: sin ellos el gasto no cabe en el techo. Diciembre ya se pasa
> por ~RD$470; el techo se empieza a cumplir en **enero**.
>
> Los dos los tiene que hacer el dueño (o su agente con permiso): son cambios de facturación en sus
> cuentas. **Yo no los ejecuto.**

> **Qué se corrigió:** la base era US$50.99 porque la tabla de gastos no incluía **Claude Pro
> (US$20)**. El gasto no subió; faltaba anotarlo. El ahorro que identifica este plan no cambia:
> sigue siendo US$17.56 al mes. Lo que cambia es de cuánto se parte y cuánto queda.

Regla de este documento: cada ahorro dice **cuánto**, **qué hay que hacer** y **qué se pierde**.
Lo que no está comprobado va marcado como *por confirmar*. Nada se ejecuta sin el visto bueno del dueño.

---

## Resumen

| | Hoy | Después del plan |
|---|---|---|
| Supabase | US$43.43 | US$33.43 |
| Claude Pro | US$20.00 | US$20.00 (no se recorta) |
| Google Workspace | US$7.56 | US$0 |
| **Total al mes** | **US$70.99** | **US$53.43** |
| **En pesos (~RD$63/US$1, estimado)** | ~RD$4,470 | **~RD$3,370** |
| **Contra el techo de RD$4,000** | 🔴 ~RD$470 por encima | ✅ ~RD$630 de margen |

**Ahorro: US$17.56 al mes (US$210 al año), sin quitarle nada a la app.**

Los dos recortes son de cosas que faxi no necesita: un proyecto de otro negocio y un correo de pago
que tiene reemplazo gratis.

### El margen que queda es flaco: ~RD$630

Eso es todo lo que hay para los gastos que **todavía no han empezado**. Y el que viene primero es el
peor: **Twilio**. Cada código SMS se cobra, y en cuanto aprueben el perfil de cumplimiento empieza a
correr con 15 testers, luego con usuarios reales.

**~RD$630 de margen se los come Twilio en pocos días si nadie pone un tope.** Así que:

👤 **Poner el tope de gasto en Twilio ANTES de que salga el primer SMS**, no después. Es la única
alarma de esta lista que puede dispararse sin que nadie esté mirando.

El suelo real sin bajar la calidad es **US$53.43**. Para ir por debajo habría que tocar Claude Pro,
el plan Pro de Supabase o `faxi-pruebas`, y las tres cosas están explicadas abajo en *Lo que conviene
NO recortar*: las tres cuestan más de lo que ahorran.

---

## Recorte 1 · Sacar `indumangflex-ai` de la organización de faxi · −US$10.00

**Lo que pasa hoy:** el plan Pro de Supabase cobra una base (US$25) más unos US$10 por cada proyecto
activo adicional. La organización de faxi tiene tres proyectos y uno, `indumangflex-ai`, es de otro
negocio. Ese US$10 lo está pagando faxi.

**Qué hacer:** mover `indumangflex-ai` a su propia organización de Supabase. Es una opción del panel
de Supabase (Project Settings → General → Transfer project), no hace falta tocar la base de datos.

**Qué se pierde:** nada de faxi. Indumangflex pasa a pagar lo suyo aparte, que es como debe ser.

**Importante:** esto **no** es borrar el proyecto. Ya se descartó borrarlo: tiene datos del otro
negocio. Se mueve, no se elimina.

---

## Recorte 2 · Cambiar Google Workspace por un correo gratis del dominio · −US$7.56

**Lo que pasa hoy:** se paga una cuenta de Google Workspace solo para tener `soporte@faxird.com`.
Ese correo aparece en las páginas legales, en las fichas de la tienda y en el panel, así que tiene
que **recibir y poder responder**.

**Opciones gratis, de mejor a peor para este caso:**

| Opción | Costo | Recibe | Responde desde soporte@faxird.com | Nota |
|---|---|---|---|---|
| **Zoho Mail** (plan gratuito, 1 dominio) | US$0 | Sí | Sí | Buzón propio con webmail y app. La opción recomendada. |
| Cloudflare Email Routing | US$0 | Sí | **No** | Solo reenvía al Gmail personal. Serviría únicamente si no hace falta responder desde la dirección del dominio. |
| Quitar el dominio y usar un Gmail | US$0 | Sí | Sí, pero con otra dirección | Hay que cambiar las páginas legales y las fichas de la tienda. Se ve peor ante Google Play. |

**Qué hacer (Zoho):** crear la cuenta gratuita, verificar `faxird.com` con un registro TXT,
cambiar los registros MX del dominio, probar que entra y sale un correo, y **solo entonces** cancelar
Google Workspace.

**Qué se pierde:** el Drive, Docs y Meet del dominio. Hoy no se usan para faxi: los archivos del
proyecto están en el repositorio y en el Drive personal.

**Orden que importa:** primero que el correo nuevo funcione, después cancelar el viejo. Si se cancela
primero, se cae `soporte@faxird.com` y eso sí es un problema con Google Play.

---

## Lo que conviene NO recortar

**Claude Pro (US$20).** Es la herramienta con la que se construye faxi. Recortar aquí es parar el
desarrollo, no ahorrar. Lo que sí está puesto es un tope duro: de Claude **no sale ni un dólar por
encima de los US$20**, con los *usage credits* apagados (pasos en `docs/GASTOS.md`). Para alcanzar
más horas dentro de esos US$20 el camino no es pagar más, es gastar menos tokens:
`docs/PROTOCOLO_TOKENS.md`.

**El plan Pro de Supabase (US$25 base).** El plan gratuito no tiene respaldos diarios y pausa los
proyectos por inactividad. Para una app con viajes reales y dinero de por medio, perder la base de
datos sin respaldo es un riesgo mucho más caro que US$25 al mes. **Se queda.**

**El proyecto `faxi-pruebas` (unos US$10).** Las reglas del proyecto obligan a probar todo cambio de
esquema ahí antes de producción. Es lo que evitó meter en producción las 25 migraciones a ciegas.
Pausarlo para ahorrar está *por confirmar* si el plan Pro lo permite, pero **no se recomienda**:
cada vez que haya que corregir algo habría que despausarlo y esperar.

---

## Gastos que todavía no llegan, y cómo llegar barato

Estos hoy están en US$0. Cuando entren usuarios reales, son los que pueden pasarse del techo.

### 1. Los códigos por SMS (Twilio) — el riesgo más grande

Cada código que se envía se cobra, y se cobra **aunque el usuario escriba mal el número**.
Hoy está en US$0 solo porque el perfil de cumplimiento sigue sin aprobar.

Cómo gastar menos cuando se desbloquee:
- **Enfriamiento entre envíos.** Que la app no permita pedir otro código antes de 60 segundos.
  Esto hay que revisarlo en el código antes de abrir el registro.
- **Validar el número antes de enviar.** Si no tiene 10 dígitos y un prefijo dominicano válido
  (809, 829, 849), no se envía nada: se corrige en el teléfono, gratis.
- **Comparar precios antes de escalar.** Twilio no es el único: Supabase Auth también acepta
  MessageBird, Vonage y Textlocal, y existe la vía de WhatsApp. La tarifa real para República
  Dominicana está *por confirmar* en la lista de precios de cada uno; no voy a poner cifras que no
  he visto.
- **Durante el piloto cerrado no hace falta pagar nada:** los 12 probadores pueden entrar con los
  Verified Caller IDs gratuitos de la cuenta de prueba de Twilio.

### 2. Google Maps y Routes

Lo revisé línea por línea hoy. **Las dos optimizaciones que importan ya están hechas:**
- `apps/passenger/src/places.ts` agrupa el autocompletado y el detalle del lugar en una sola sesión
  facturable (*session token*). Sin esto se paga por cada letra que el usuario escribe; es el error
  caro que comete casi todo el mundo y aquí está evitado.
- `apps/passenger/app/search.tsx` espera a que el usuario termine de escribir antes de consultar.
- La migración 022 guarda las rutas en caché por 6 horas en el servidor.

O sea: **no hay un ahorro fácil pendiente en el código de Maps.** Lo que falta es vigilancia:
el tramo gratuito mensual de Google cambia por producto y está *por confirmar* en la consola.

Lo que sí falta hacer y es gratis: **poner un presupuesto con alertas en Google Cloud** (50 %, 90 %,
100 %). Comprobado el 29-nov: no hay ninguno. Sin eso, un error en un bucle puede generar una
factura de cientos de dólares sin que nadie se entere hasta que llegue.

### 3. Apple · US$99 al año

**Posponer.** No se paga hasta que la versión de Android esté funcionando con usuarios reales.
Pagarlo antes es US$99 congelados sin devolver nada.

### 4. Expo

Plan gratuito. Los builds de Android se agotaron en noviembre y se renovaron el 1 de diciembre.
Mientras no haya que compilar varias veces por semana, no hace falta pagar.

---

## Qué hacer, en orden

1. **Poner el presupuesto con alertas en Google Cloud.** Gratis, 5 minutos, y es lo único que hoy
   protege contra una factura sorpresa.
2. **Mover `indumangflex-ai` a su propia organización.** −US$10, sin riesgo.
3. **Montar Zoho Mail con `faxird.com`, probarlo, y después cancelar Google Workspace.** −US$7.56.
4. Antes de abrir el registro a usuarios reales: revisar el enfriamiento entre códigos SMS y la
   validación del número en el teléfono.

Los pasos 2 y 3 los tiene que hacer el dueño o el agente del navegador: son cambios de facturación y
de dominio, fuera de lo que yo puedo tocar.

---

## Defensa contra el fraude de SMS · hecho en código el 12-dic-2026

El riesgo no es que los usuarios gasten: es que **alguien ajeno gaste por ti**. El fraude se llama
*SMS pumping* y funciona así: el atacante mete números de países caros en la pantalla de registro,
tu app pide el código, y tú pagas cada SMS. No hace falta que nadie se registre.

**Tres puertas. Dos ya están puestas en el código; la tercera es del dueño.**

### 1 · Solo números dominicanos · ✅ hecho

`packages/core/src/format.ts` aceptaba **cualquier número internacional** si empezaba por `+` y
tenía entre 10 y 15 dígitos. Un `+880…` de Bangladés pasaba y se le mandaba un SMS.

Ahora solo pasan **809, 829 y 849**. faxi opera en Santo Domingo y cobra en efectivo: un número de
otro país no puede ser un usuario legítimo. Comprobado con 9 casos: los dominicanos (con y sin el
`1`, con y sin `+`) pasan; Bangladés, España y Estados Unidos se rechazan.

### 2 · Enfriamiento de 30 s entre códigos · ✅ hecho

El botón "Recibir código por SMS" (`packages/ui/src/auth.tsx`) **no tenía ninguna espera**. Cada
toque era un SMS cobrado: diez toques, diez SMS. El de "Reenviar" sí tenía cuenta atrás, pero sin
guarda contra el doble toque, así que un toque doble mandaba dos.

Ahora los dos usan el mismo `useCooldown(30)`, con el botón deshabilitado y la cuenta atrás visible.
Cubre **las dos apps**: pasajero y conductor comparten estos componentes.

### 3 · Geo Permissions en Twilio · 👤 PENDIENTE, del dueño

Las dos puertas de arriba están en la app, y **una app se puede saltar**: quien sepa lo que hace
llama a la API de Supabase directamente, sin pasar por la pantalla. La única defensa que no se
puede evitar está en Twilio.

**Console → Messaging → Settings → Geo Permissions → dejar solo República Dominicana.**

No se puede hacer por API (Twilio lo prohíbe por seguridad) y solo lo puede hacer el dueño o un
administrador de la cuenta. **Hay que ponerlo antes del primer SMS**, no después.

Conviene además revisar el límite de SMS por hora en Supabase (Authentication → Rate Limits), que
es el tope del lado del servidor.
