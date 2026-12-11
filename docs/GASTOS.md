# faxi · Gastos

Techo vigente, fijado por el dueño el **11-dic-2026**: **RD$4,000 al mes** (~US$63) hasta que faxi
genere dinero propio. ~~Techo anterior: US$100 al mes (25-nov).~~
Nadie contrata ni mejora un plan sin su visto bueno, aunque quepa en el techo.

> **La conversión es estimada.** Se usa ~RD$63 por US$1. No hay una tasa verificada en estos docs,
> así que **las cifras en pesos son aproximadas** y las de dólares son las de la factura.

> **Dato del dueño, sin comprobar (11-dic):** dice que en 3 meses se han ido más de **RD$18,000**.
> No se puede verificar aquí: **esta tabla solo tiene diciembre.** Faltan octubre y noviembre.

Plan para bajar la factura: `docs/PLAN_GASTOS.md`. Los dos recortes de ahí (−US$17.56) **ya no son
opcionales**: son lo que hace falta para cumplir el techo nuevo.

Solo se anota lo **verificado**: un cargo del banco, una factura o una pantalla de facturación.
Lo estimado va marcado como tal.

---

## Diciembre 2026

| Fecha | Servicio | Monto | Comprobado en |
|---|---|---|---|
| 1-dic | Supabase (plan Pro) | US$43.43 | Cargo Banco Popular |
| 1-dic | Google Workspace (faxird.com) | US$7.56 | Cargo Banco Popular |
| — | Claude Pro | US$20.00 | **Declarado por el dueño el 6-dic; falta ver el cargo** |
| | **Total del mes hasta ahora** | **US$70.99** (~RD$4,470) | |
| | **Techo** | RD$4,000 (~US$63) | |
| | **Diferencia** | 🔴 **~RD$470 POR ENCIMA** | |

> **Diciembre se pasa del techo nuevo.** No por mucho, pero se pasa. No hay nada que recortar a
> mitad de mes que lo arregle hacia atrás: los cargos de Supabase y Workspace ya se hicieron el
> 1-dic. **El techo se cumple a partir de enero**, y solo si se hacen los dos recortes de
> `docs/PLAN_GASTOS.md`. Con ellos: US$53.43 (~RD$3,370), que sí cabe.

> **Corregido el 6-dic-2026.** Esta tabla no incluía Claude Pro. Se llevaba la cuenta de lo que paga
> la app y se olvidó la herramienta con la que se construye. El total del mes no era US$50.99: es
> US$70.99.

---

## Octubre y noviembre 2026 · FALTAN

| Mes | Total | Comprobado en |
|---|---|---|
| Octubre 2026 | — | **Falta** |
| Noviembre 2026 | — | **Falta** |

👤 **Del dueño:** mirar los cargos del Banco Popular de esos dos meses y pasarlos. Sin ellos no se
puede comparar lo que de verdad se gastó con los ~RD$18,000 que recuerda, ni saber si el gasto
venía subiendo o bajando.

---

## Lo que cada servicio cuesta y por qué

### Supabase · US$43.43 · plan **Pro**
Base del plan Pro US$25, más unos US$10 por cada proyecto adicional activo.
La organización `faxi` tiene **tres** proyectos:

| Proyecto | Para qué | ¿Es de faxi? |
|---|---|---|
| `faxi` | Producción | Sí |
| `faxi-pruebas` | Pruebas, obligatorio por las reglas del proyecto | Sí |
| `indumangflex-ai` | **Otro negocio** | **No** |

**Unos US$10 al mes de esta factura no son de faxi.** Conviene mover `indumangflex-ai` a su propia
organización, o al menos contarlo como gasto de Indumangflex y no de faxi.

El plan Pro **incluye respaldos diarios**. Eso cubre el riesgo de pérdida de datos que estaba anotado
como pendiente en `docs/ESTADO.md`.

### Claude Pro · US$20.00
La suscripción con la que se desarrolla faxi. **El techo que fijó el dueño el 6-dic es claro: de
Claude no debe salir ni un dólar por encima de los US$20 de la suscripción.**

Eso no se cumple solo, hay que apagarlo: Claude cobra aparte con los **créditos de uso** (*usage
credits*) cuando se pasa del límite del plan. Si están encendidos, se sigue trabajando y se factura
por fuera. Si están apagados, al llegar al límite simplemente hay que esperar a que se reinicie la
ventana, y **no se puede gastar más de los US$20**.

Cómo dejarlo blindado (lo hace el dueño, una vez):
1. En Claude Code, `/usage-credits` → abre Ajustes → Uso en claude.ai.
2. En **Usage credits**, apagarlos. Si se prefiere dejarlos encendidos por si acaso, poner el
   **límite de gasto mensual en US$0**.
3. Comprobar: `/usage` muestra una fila de créditos de uso **solo mientras están encendidos**. Si la
   fila no aparece, están apagados y el tope está garantizado.

### Google Workspace · US$7.56
Correo del dominio `faxird.com` (soporte@faxird.com). Una cuenta.

### Twilio · US$0 este mes
La cuenta está fondeada desde octubre y no se ha gastado nada, porque el perfil de cumplimiento
sigue sin aprobar y no sale ningún SMS. **Cuando apruebe, esto empieza a costar**: cada código que
se envía a un usuario se cobra. Hay que volver a mirarlo entonces.

### Google Maps y Routes · US$0 hasta el 29-nov
Comprobado en Google Cloud por el agente: gasto del mes en cero.
**Es el mayor riesgo de gasto futuro.** Con viajes reales, cada cotización y cada ruta cuestan.
La caché de rutas de 6 horas (migración 022) es lo que más ahorra ahí.

> **Hallazgo del 11-dic que conviene no olvidar.** Routes API estaba topada en **100 solicitudes
> por día**. El valor por defecto de Google es "Ilimitado", así que ese 100 lo puso alguien, y
> nadie sabía que estaba. El código hace **4 llamadas a Routes por cotización** (`quote.tsx:26`,
> `passenger/trip.tsx:50` y `:55`, `driver/trip.tsx:38`), así que **la app se habría quedado sin
> rutas a las ~25 cotizaciones del día**, el primer día de lanzamiento.
>
> Y no se habría visto como una falla: `packages/core/src/api.ts:70-78` atrapa el error a propósito
> y devuelve `null`, con lo que la app sigue con la línea recta. No habría salido ningún error en
> pantalla — solo precios peores a partir de media mañana. Ya está en 3,000.

### Expo · US$0
Plan gratuito. Los builds de Android se agotaron en noviembre y se renuevan cada mes.
Si hiciera falta compilar más seguido, habría que pagar, y eso lo decide el dueño.

### Google Play Console · pagado
US$25, una sola vez, ya pagado. No es gasto recurrente.

---

## Lo que todavía no se paga

| Servicio | Costo | Cuándo haría falta |
|---|---|---|
| Apple Developer Program | US$99 al año (unos US$8/mes) | Solo si se hace la versión de iPhone |
| Twilio, mensajes | Por mensaje enviado | Cuando aprueben el perfil y entren usuarios |
| Google Maps y Routes | Por llamada | Cuando haya viajes reales |

---

## Alarmas que hay que poner

- **Google Cloud:** ✅ **HECHO el 11-dic-2026.** Presupuesto **"faxi alerta US$1"**: mensual, de
  **US$1**, en "Mi cuenta de facturación", tipo **Solo alertas** (no pausa servicios), alcance
  **todos los proyectos y todos los servicios**. Avisos al **50 % (US$0.50), 90 % (US$0.90) y
  100 % (US$1.00)**, por correo a los administradores de facturación. Hoy marca **$0.00 de $1.00**.
  Se puso bajo a propósito: el gasto es US$0, así que **el primer centavo avisa**. Un tope de
  US$100 no serviría de alarma — solo sonaría cuando Maps ya se hubiera comido el techo del mes.
  > **Un presupuesto de Google Cloud NO corta el gasto.** Solo manda un correo. Es una alarma, no
  > un tope. El tope de verdad es la **cuota por API**, que es otra cosa y **ya está puesta** (abajo).
- **Cuota por API en Maps:** ✅ **HECHA el 11-dic-2026** en `faxi-511103`. Topes diarios:

  | API · cuota | Antes | Ahora |
  |---|---|---|
  | Routes API · `ComputeRoutes` por día | **100** | **3,000** |
  | Places API (New) · autocompletado por día | 175,000 | **6,000** |
  | Places API (New) · detalle de lugar por día | 125,000 | **6,000** |
  | Maps 3D SDK for Android | Activada, sin uso | **Desactivada** |

  Siguen activas solo **Maps SDK for Android**, **Places API (New)** y **Routes API**. La
  geocodificación de Google no está activada y no hace falta: `apps/passenger/src/location.ts:15`
  usa el geocodificador del propio teléfono (`expo-location`), que no se factura.

  > **Una cuota SÍ corta.** No es una alarma como el presupuesto: cuando se agota, Google rechaza
  > las llamadas. **Si algún día la app se queda sin rutas o sin buscador de direcciones a media
  > tarde, lo primero que hay que mirar es esta tabla, no el código.**

  **3,000 y 6,000 son estimaciones, no mediciones.** Con 0 tráfico real no hay nada que medir. Los
  supuestos fueron ~75 viajes/día y ~225 cotizaciones/día sobre 1,500 usuarios, por 4 llamadas a
  Routes por cotización. En cuanto haya tráfico de verdad, **estos números se suben, no se bajan**.

  **Las cuotas por minuto no se tocaron** (Routes 30/min, Places autocompletado 12,000/min). La de
  Routes, 30 por minuto, es la que podría apretar en una hora punta: revisarla con tráfico real.
- **Twilio:** revisar el saldo y poner un tope cuando empiece a enviar mensajes.
- **Claude:** comprobar con `/usage` que los créditos de uso están apagados (o su límite en US$0).
  Es la única alarma de esta lista que, bien puesta, hace imposible pasarse.
- **Supabase:** vigilar el uso cuando empiecen los viajes reales; el Pro incluye una cuota y lo que
  pase de ahí se cobra aparte.

---

## Cómo se anota aquí

Cada cargo nuevo se añade a la tabla del mes con su comprobante. Al cerrar el mes se suma y se
compara con el techo. Si el total se acerca al 80 % del techo, se avisa al dueño antes de que pase.
