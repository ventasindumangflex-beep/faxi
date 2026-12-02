# faxi · Gastos

Techo fijado por el dueño el 25-nov-2026: **US$100 al mes** hasta que faxi genere dinero propio.
Nadie contrata ni mejora un plan sin su visto bueno, aunque quepa en el techo.

Plan para bajar la factura: `docs/PLAN_GASTOS.md` (ahorro identificado: US$17.56 al mes).

Solo se anota lo **verificado**: un cargo del banco, una factura o una pantalla de facturación.
Lo estimado va marcado como tal.

---

## Diciembre 2026

| Fecha | Servicio | Monto | Comprobado en |
|---|---|---|---|
| 1-dic | Supabase (plan Pro) | US$43.43 | Cargo Banco Popular |
| 1-dic | Google Workspace (faxird.com) | US$7.56 | Cargo Banco Popular |
| | **Total del mes hasta ahora** | **US$50.99** | |
| | **Queda del techo** | **US$49.01** | |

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

- **Google Cloud:** no hay ningún presupuesto ni alerta configurada (comprobado el 29-nov).
  Hace falta un presupuesto mensual con avisos al 50 %, 90 % y 100 %.
- **Twilio:** revisar el saldo y poner un tope cuando empiece a enviar mensajes.
- **Supabase:** vigilar el uso cuando empiecen los viajes reales; el Pro incluye una cuota y lo que
  pase de ahí se cobra aparte.

---

## Cómo se anota aquí

Cada cargo nuevo se añade a la tabla del mes con su comprobante. Al cerrar el mes se suma y se
compara con el techo. Si el total se acerca al 80 % del techo, se avisa al dueño antes de que pase.
