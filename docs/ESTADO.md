# faxi · Estado del proyecto

> Esta es la verdad del proyecto. Si no está aquí, no pasó. Equipo y cargos: `docs/EQUIPO.md`.
>
> **Techo de gasto (6-dic-2026):** US$100 al mes en total (`docs/GASTOS.md`), y de **Claude no sale
> ni un dólar por encima de los US$20** de la suscripción: los *usage credits* van **apagados**.
> Protocolo para gastar menos tokens: `docs/PROTOCOLO_TOKENS.md`.

## 🔴 Tablero al 25-nov-2026

> **Comprobado el 10-dic-2026** (lo que se pudo verificar desde aquí):
> - **Supabase producción: el ref estaba mal escrito.** No es `opehqsltrzhtsqqlctdg` (ese proyecto
>   está muerto): es **`el ref de faxi`**, recreado el 1-nov. Corregido en `CLAUDE.md`,
>   `docs/LO_QUE_TE_TOCA.md`, `supabase/PRODUCCION_PRIMER_ADMIN.sql` y `docs/PENDIENTES_PRODUCCION.md`.
> - **Producción al día:** `ACTIVE_HEALTHY`, 25 migraciones hasta `despacho_por_recuadro` (025).
>   Avisos de seguridad: ninguno real (las 37 funciones `security definer` son el diseño; las 2
>   tablas con RLS sin políticas quedan cerradas a la API, que es lo correcto).
> - **`indumangflex-ai` sigue en la organización de faxi** (`jcdlukkqelcxxbbapbga`): los ~US$10/mes
>   de `docs/PLAN_GASTOS.md` siguen sin recortarse.
> - **Expo: sin compilaciones nuevas desde el 18-nov.** Conductor versión 5 (`.aab`) **caduca en
>   Expo el 18-dic**. La clave de firma equivocada (EA:B6) sigue sin corregir.
> - ~~**Revisión del conductor: NO SE PUDO COMPROBAR.**~~ **RESUELTO el 11-dic:** Google
>   **aprobó y publicó** el conductor el **1-dic-2026 a las 3:58 a.m.**, dos días después del envío.
>   Comprobado en Play Console por el agente del navegador. Ojo para la próxima: el Gmail conectado
>   es `indumangflex@gmail.com` y **no recibe nada de faxi** (ni Play, ni Twilio, ni Supabase, ni
>   Expo), así que estas cosas hay que mirarlas en la consola, no en el correo.


**Lo que tranca todo:**

| Qué | Estado | De quién depende |
|---|---|---|
| **Clave de Places · solo falta el perfil `production`** | 👤 Del dueño, **antes del siguiente build** | El 11-dic se comprobó: en development y preview el pasajero lleva `faxi-places` ✅. En **production está oculta (Sensitive)** y solo el dueño puede revelarla — y es el perfil que va a la tienda. Si llevara otra clave, el buscador de direcciones falla con error de permisos en cuanto haya tráfico, y hoy no se nota porque nadie busca direcciones. Detalle: `docs/MAPA_ANDROID.md` |
| ~~Conductor: los refs de Supabase de dev/preview no coinciden con production~~ | **NO ES UN FALLO** · comprobado el 11-dic | el ref que llevan dev/preview es el de **faxi-pruebas** y el de production es el de **faxi**. O sea: los builds de prueba hablan con la base de pruebas y los de producción con producción. **Está como manda la regla 1 de `CLAUDE.md`. No tocar.** |
| **Geo Permissions de Twilio sin poner** | 👤 Del dueño, **antes del primer SMS** | Console → Messaging → Settings → Geo Permissions → **solo República Dominicana**. Es la única defensa contra el fraude de SMS que no se puede saltar desde fuera de la app. No se puede por API. Detalle: `docs/PLAN_GASTOS.md` |
| **Twilio** · perfil de cumplimiento sin aprobar (error 20003) | Trancado | Twilio Trust Hub. **Ningún SMS funciona en producción.** Los testers no pueden entrar |
| ~~**Video de ubicación en segundo plano** (conductor)~~ | **RESUELTO** | Play aceptó el video de YouTube y **aprobó la app el 1-dic**. No hay que grabar ni regrabar nada |
| **Verificadores del pasajero** · **6 de 12 aceptaron** (11-dic-2026) | Faltan 6 | CEO y Virgilio. 15 invitados. Los 14 días de Google **no han empezado** |
| **Verificadores del conductor** · **0 de 12 aceptaron** (11-dic-2026) | Faltan 12 | 15 invitados, **ninguno entró al enlace**. La app está aprobada y publicada, pero nadie la prueba |
| ~~Mapa: faltaban huellas SHA-1 en la clave de Maps~~ | **RESUELTO el 30-nov** · comprobado en el teléfono: el mapa carga | La app **sí lleva** la clave correcta (`faxi-maps-android-2`, proyecto `faxi-511103`): comprobado en el manifest de la APK de producción. El mapa fallaba porque a esa clave le faltaban las huellas de firma de Play. Ya se añadieron en Google Cloud. **No hizo falta recompilar.** El dueño confirmó el 30-nov que el mapa carga en el Android de pruebas. |
| ~~Nota anterior: "las apps llevan la clave de Firebase"~~ | **ERA FALSA** | Se dedujo de buscar la clave solo en ASCII dentro de la APK; el manifest de Android guarda el texto en UTF-16, así que la clave de Maps no apareció en esa búsqueda. Corregido el 29-nov-2026. |

**App de pasajeros (com.faxi.app):** publicada en prueba cerrada desde el 17-nov-2026, versión 4 (1.0.0). Ficha completa, 5 capturas, 10 declaraciones. 15 testers en la lista "Probadores". Enlace: `https://play.google.com/apps/testing/com.faxi.app`

**App de conductores (com.faxi.conductor):** **aprobada y publicada por Google el 1-dic-2026**, pista Alpha **activa**, versión 5 (1.0.0), "Disponible para verificadores específicos". Firma E8:7B correcta, ficha completa con 4 capturas, cuenta demo verificada, las dos declaraciones de ubicación aceptadas con el video de YouTube. Enlace de verificadores: `https://play.google.com/apps/testing/com.faxi.conductor`

> **Lo más urgente que le toca al dueño:** repartir ese enlace y que la gente lo **acepte**. Hoy van **0 de 12**. Es gratis, no depende de Twilio y es **lo único que arranca el reloj de los 14 días**.

**Expo:** compilaciones de Android del plan gratis agotadas hasta el **1-dic-2026**. La clave de firma del conductor en Expo sigue siendo la equivocada (EA:B6): hay que corregirla antes del próximo build. El `.aab` actual se firmó por fuera y es válido.

**Cuenta demo de producción:** existe un conductor demo aprobado (Toyota Corolla 2021, placa A777001) y un pasajero demo. Son números de prueba de Supabase: no envían SMS. **El número y el código no se escriben aquí**; están en Supabase → Authentication → Providers → Phone → *Test phone numbers and OTPs*, y en Play Console → Contenido de la app → Acceso a la app. Borrar las dos cuentas cuando termine la revisión de Google.

### ✅ Conductor APROBADO Y PUBLICADO · 1-dic-2026

La versión 5 (1.0.0) de **faxi Conductor** se envió a revisión de Google, con autorización escrita del dueño ("Si lo autorizo envíala").

- Las dos declaraciones de ubicación quedaron guardadas y los dos errores de la versión desaparecieron.
- Play aceptó el video de YouTube: `https://www.youtube.com/watch?v=It6t5P6Mz_k` (no listado, 30 s).
- Se enviaron **14 cambios**: la versión, el país (RD), los verificadores, la ficha y "Reanudar el segmento", que activa la pista Alpha.
- Play quedó en "verificaciones rápidas" (hasta 14 min). Al pasarlas entra en revisión solo.
- Única advertencia, sin importancia: no hay archivo de desofuscación.

~~**Riesgo conocido:** el video no muestra el aviso "Uso de tu ubicación"...~~ **NO PASÓ.** Google
aprobó sin objetar el video. **No hay que regrabar nada.** La pista Alpha quedó **Activa** con la
versión 5 (1.0.0), "Disponible para verificadores específicos".

**Ya aprobó.** El enlace para los conductores es `https://play.google.com/apps/testing/com.faxi.conductor` y **ya se puede repartir**.

---

### Conductor · dónde quedó el 29-nov por la noche

**Hecho:**
- Versión 5 (1.0.0) en borrador, llegó a la vista previa. Play detectó los permisos y pidió las dos declaraciones.
- **Declaración de ubicación en segundo plano: GUARDADA.** Aparece en Completadas con fecha 29-nov. Play aceptó el enlace de YouTube sin error.
- Video: `https://www.youtube.com/watch?v=It6t5P6Mz_k` (no listado, 30 s, recortado del original de 2:37).
- Los errores de la versión bajaron de 2 a 1.

**Estado al cierre del 29-nov:** las DOS declaraciones quedaron guardadas y los dos errores de la versión 5 desaparecieron. Solo queda confirmar la versión y enviar.

**Lo que falta, por orden:**
1. ~~Declaración de servicio en primer plano~~ · **HECHA.** Marcada la casilla "Uso compartido de la ubicación iniciado por el usuario" con el mismo video. Ojo: "Actualizaciones de la ubicación en segundo plano" NO es una casilla, es el título del grupo.
2. Comprobar que el error que queda desaparece y que el botón de enviar a revisión se habilita.
3. ~~Autorización escrita del dueño~~ · **CONCEDIDA el 29-nov-2026**: "Si lo autorizo envíala". Con ella, el agente confirma la versión 5 y pulsa enviar a revisión.

**Riesgo asumido a conciencia:** el video no muestra el aviso "Uso de tu ubicación" (la app solo lo muestra la primera vez y ya estaba aceptado). Si Google rechaza por eso, hay que borrar los datos de la app, regrabar 30 s y reenviar.

**Límite de gasto:** US$100 al mes hasta que faxi genere dinero (decisión del CEO, 25-nov-2026). Control de gastos: `docs/GASTOS.md`. **Diciembre va en US$50.99** (Supabase Pro US$43.43 + Google Workspace US$7.56). Ojo: unos US$10 de la factura de Supabase son del proyecto `indumangflex-ai`, que es de otro negocio. El plan Pro **sí incluye respaldos diarios**, así que el riesgo de respaldos que estaba anotado queda cubierto.

**Auditoría técnica (26-nov-2026).** Verificado: el precio se calcula en el servidor y no se puede manipular desde el teléfono; dos conductores no pueden aceptar el mismo viaje (bloqueo `FOR UPDATE`); la comisión cuadra al centavo; las funciones de admin comprueban `is_admin()` por dentro; un pasajero no ve el viaje de otro. No se encontró ninguna vulnerabilidad crítica.

Aplicadas en **pruebas y en producción**, con autorización del dueño:
- **024** · las 19 políticas RLS ya no evalúan `auth.uid()` fila por fila. Medido: 108,4 ms → 49,7 ms sobre 50.000 ubicaciones (2,2×). Más 15 índices en claves foráneas.
- **025** · el despacho descarta por recuadro antes de calcular distancias. Medido: 4,67 ms → 2,18 ms por viaje con 21 conductores repartidos en 55 km (2,1×), ofreciendo a los mismos conductores. Antes el costo crecía ~0,35 ms por cada conductor conectado.

Costo medido por operación: ubicación del conductor 0,56 ms · cotizar 1,01 ms · pedir viaje 2,18 ms. **La base de datos no es el cuello de botella** para 1.000 viajes diarios. Los límites reales, por orden: Twilio (hoy nadie puede entrar), las conexiones de Auth fijas en 10, y las conexiones simultáneas de Realtime.

Pendiente de la auditoría: pruebas de concurrencia con usuarios en paralelo (no medidas), auditoría de las pantallas de las apps, tope de gasto en Google Cloud, y medición de lo que pasa dentro de la app.

---

## Historial

> **Al 2-nov-2026:** producción (faxi) con las migraciones 001–022, función `route` y huella igual a faxi-pruebas; tarifas por tramos (Económico 15 km ≈ RD$485), ruta real por las calles (necesita el secreto `GOOGLE_ROUTES_KEY`),
> rediseño completo y compilaciones `.aab` de producción hechas (build 3). Falta: verificación de identidad de Google Play, aprobación de Twilio y los 12 probadores (14 días). Subida paso a paso: `docs/SUBIDA_A_PLAY.md`.
> **Decisión del dueño (2-nov):** el **logo actual se queda** (no hay cambio de íconos; los `.aab` de producción son los definitivos). Lo que falta para operar está en `docs/DESPUES_DEL_LANZAMIENTO.md`.
> **Decisión del dueño:** no se cargan los hoteles por ahora; la lista de Zonas queda vacía y la regla de 200 m del INTRANT no se aplica hasta que se carguen (queda como riesgo legal anotado).

Resumen simple de lo hecho y lo que falta. Detalle técnico en `docs/LANZAMIENTO.md`, `docs/PENDIENTES_PRODUCCION.md` y `docs/REVISION_LEGAL.md`.

## ✅ Lo que ya está hecho

### Las apps
- **App de pasajeros:**
  - Entra con SMS, busca direcciones, cotiza y pide viajes.
  - Muestra al conductor en el mapa.
  - Pago en efectivo, calificación, compartir viaje, botón 911, soporte y eliminar cuenta.
  - Pantalla de entrada con el degradado de la marca (`docs/marca/faxi-inicio.png`). En la pantalla de precios, la rayita sube y baja la lista y el botón **Solicitar** siempre se ve.
- **App de conductores:**
  - Registro con documentos: licencia, cédula, no antecedentes, foto, **carnet del INTRANT**, **antidoping**, matrícula, seguro y fotos del carro.
  - Casilla para aceptar los términos.
  - Conectarse, recibir viajes con sonido y vibración, llevar el viaje paso a paso y cobrar en efectivo.
  - Ganancias, con **lo que debe de comisión y dónde pagar**.
- **Panel de administración (en la Mac):**
  - Aprobar conductores y documentos.
  - Ver viajes, tarifas y ajustes, soporte.
  - **Comisiones**: deudas y registrar pagos.
  - **Zonas**: hoteles donde no se recoge.
- Avisos (push), informes de errores (Sentry) e íconos.

### Reglas del negocio (en el servidor)
- Precios, comisión del **10 %**, estados del viaje y búsqueda de conductor.
- **Espera:** 5 minutos gratis entre "Llegué" e "Iniciar"; después se cobra la tarifa por minuto de la categoría (migración 016).
- **Aeropuerto:** recargo fijo opcional, apagado en RD$0; solo el SUPER_ADMIN lo cambia en Zonas. Los peajes no se cobran aparte (migración 017).
- **Documentos vencidos:** con un documento vencido el conductor no se conecta; revisión diaria a las 3:00 a. m.; lista en el panel → Conductores (migración 015).
- **Datos:** ubicaciones y avisos 90 días, documentos rechazados 1 año, viajes 10 años (se anonimizan, no se borran). Plazos editables por el SUPER_ADMIN (migración 018).
- Zona: **Gran Santo Domingo** (Distrito Nacional + provincia Santo Domingo). **Haina fuera** en el piloto.
- **Solo efectivo.**
- **Comisión semanal:**
  - El conductor paga **cada lunes**.
  - Si debe más de **RD$1,000** no puede conectarse.
  - Al registrar su pago, vuelve a poder conectarse.
- **Cuentas para pagar la comisión** (Banreservas, Popular, BHD): solo las ven los conductores aprobados. Están cargadas en faxi-pruebas.
- **Carros de máximo 15 años** (hoy 2011 o más nuevo). El año mínimo sube solo cada año.
  El límite vive en `MAX_VEHICLE_AGE_YEARS`: **15 en producción, 0 en faxi-pruebas** (lo necesita
  la prueba 001). Si se cambia en pruebas, la prueba 001 falla.
- **No se recoge a menos de 200 m de hoteles** de la lista (regla del INTRANT).
- Privacidad:
  - El pasajero solo ve la ubicación y el teléfono del conductor durante el viaje.
  - La ubicación en vivo es privada.
  - La seguridad se revisó.

### Base de datos
- **faxi-pruebas** tiene las migraciones **001–020** (30-oct). Probadas: FAXI OK, FAXI MÓVIL OK, 005, 006, 009 (zonas) y 016 (espera) después de la 017, y las nuevas 017 (aeropuerto) y 018 (retención). Huella medida con 001–020: 23 tablas · 80 funciones · 46 políticas · 41 triggers · 57 índices · 4 tareas programadas. Tipos de las 3 apps: OK.
- **019 (30-oct):** se encontró que cualquier usuario con sesión podía leer la cuenta de pago de las comisiones llamando a `setting_text()`; la 019 cierra `setting_text` y `setting_num`. Probado con FAXI 019 OK.
- **020 (30-oct):** los archivos de documentos borrados (por la retención 018 o por borrar la cuenta) se encolan y la Edge Function `purge-storage` los quita de Storage cada día. Probada de punta a punta en faxi-pruebas (respuesta 200, archivo borrado, cola marcada). En producción hay que desplegar la función y crear el secreto `faxi_purge_url` (ver `docs/PASOS_DEL_DUENO.md`). Los códigos OTP los maneja Supabase Auth.
- **021–025 (26-nov):** rendimiento. La 024 reescribió 19 políticas RLS a `(select auth.uid())` y
  añadió 15 índices de clave ajena; la 025 filtra el despacho por un recuadro de coordenadas antes
  de calcular distancias (medido: con 21 conductores en línea, `request_trip` pasaba de 2,75 ms a
  9,67 ms). Probadas en faxi-pruebas y **aplicadas en producción el 26-nov** con permiso del dueño.
- Al día de hoy van **001–025**. Huella con 001–025: 24 tablas · 81 funciones · 76 índices.
- Lo que falta en producción está en `supabase/PRODUCCION_PEGAR.sql` (ver `docs/PASOS_DEL_DUENO.md`).

### Mapa
- El código del mapa ya está arreglado:
  - limpia la clave;
  - el build falla con un mensaje claro si falta la clave;
  - si el mapa no carga, sale un aviso amarillo.
- Clave nueva de Google Maps creada y cargada en Expo (Development y Preview).
- ✅ **Mapa funcionando en Android (15-oct)** con la app de prueba (APK, perfil *preview*): calles de Santo Domingo, ubicación y búsqueda.

### Web, dominio y correo
- Página web publicada en **faxi.netlify.app**: privacidad, términos, términos de conductores, eliminar cuenta y soporte.
- El sitio vive en `sitio/` y **se genera** con `node scripts/build_sitio.mjs` desde
  `apps/admin/src/legal/`. No se edita `sitio/` a mano: se edita el legal y se regenera.
  (`faxi.com` no es nuestro; el dominio propio es **faxird.com**.)
- Fichas de las tiendas (textos, capturas, declaraciones): `docs/tiendas/FICHAS.md`.
- Dominio **faxird.com** comprado y agregado en Netlify.
- Google Workspace: admin@faxird.com con el alias **soporte@faxird.com**.
- Recordatorio en tu Google Calendar: **25-oct, pagar Google Workspace** (la prueba gratis vence alrededor del 28-oct).

### Legal (borradores, falta abogado)
- **Términos para conductores v1.1, términos de pasajeros v1.1 y privacidad v1.1**, ajustados con la revisión legal previa.
- Lista de lo que falta, en `docs/REVISION_LEGAL.md`.

### Decisiones tomadas
- Comisión: **10 %**, pago los lunes, límite de deuda de **RD$1,000** (desde el 22-oct; antes 20 % y RD$2,000).
- **(29-oct) Espera 5 min gratis; peajes no se cobran aparte, solo un recargo fijo opcional del aeropuerto (el monto lo define el dueño); la regla de 200 m de hoteles se queda; los viajes se anonimizan a los 10 años (la contadora debe confirmarlo).**
- Carros de máximo 15 años (como Uber).
- Haina fuera.
- Durante el piloto cerrado se cobra a tu cuenta personal. Luego se cambia a la de la empresa.
- **(16-oct) Sin registro en el INTRANT por ahora** (decisión del dueño, conociendo el riesgo de multas y retenciones). Sí se hacen la empresa con RNC y la póliza de responsabilidad civil. Los términos v1.2 ya no dicen que faxi esté registrada, y la publicidad tampoco puede decirlo.

## ⏳ Lo que falta

### 🟢 Se puede hacer ya (sin la empresa)
1. ~~Instalar la app de prueba y ver el mapa~~ ✅ hecho el 15-oct. ~~Borrar la clave vieja `faxi-maps-android`~~ ✅ 26-oct. Queda una "Copia de faxi-maps-android-2" sin uso conocido: revisar y borrar si no se usa.
2. **faxird.com:** los 2 registros DNS en Squarespace (`docs/LANZAMIENTO.md`, arriba) y confirmar el correo de contacto del dominio ("Acción requerida", para que no lo suspendan).
3. **Correo:** completar la configuración que pide Google Workspace ("Acción necesaria"), para que los correos no lleguen a spam.
4. **Hacer privado el repositorio** en GitHub.
5. **Cargar los hoteles** en el panel → *Zonas* (guía para Virgilio en `docs/HOTELES_ZONAS.md`; plantilla en `docs/plantilla-hoteles.csv`). Crear el usuario ADMIN de Virgilio con `supabase/CREAR_ADMIN_VIRGILIO.sql` (solo lo corre el dueño).
6. **Números de prueba sin SMS** en Supabase (faxi-pruebas), para usar 2 teléfonos.
7. **App del conductor** (27-oct): conductor de prueba registrado con sus 6 documentos y aprobado en el panel; se conecta y ya completó un viaje de prueba (cobro y calificación bien).
   - **Mapa:** la clave de Maps que tenía `faxi-conductor` en Expo era distinta a la del pasajero. Se corrigió el 27-oct y se hizo el build `b9c25fae` (APK preview). El paquete `com.faxi.conductor` y su SHA-1 ya están en `faxi-maps-android-2`. **Confirmado el 28-oct en un teléfono: el mapa del conductor carga** con ese build (Santo Domingo, estado "En línea"). No hace falta tocar nada más en Google para el mapa.
   - **Twilio sin aprobar:** solo manda SMS a números verificados (error 21608). Antes del piloto hay que completar el **Primary Customer Profile** en Twilio → Trust Hub. Mientras tanto: verificar cada número en *Verified Caller IDs*, o usar números de prueba con código fijo en Supabase (solo faxi-pruebas).
   - **Pendiente de limpieza:** al terminar las pruebas, borrar los números de prueba con código fijo en Supabase (faxi-pruebas → Authentication → Sign In / Providers → Phone).
8. **Viaje completo con 2 teléfonos** (pasajero y conductor).
10. **Pagar Google Workspace** antes del 28-oct.
11. **Piloto cerrado** con amigos y conductores que ya trabajan en Uber o inDrive (ya tienen carnet y antidoping).
12. Decidir:
    - el **monto del recargo del aeropuerto** (hoy RD$0 = apagado);
    - confirmar con la contadora los **10 años** de los viajes;
    - el **WhatsApp de soporte**.

### 🔴 Necesita la empresa (RNC)
13. **Empresa con RNC.** Es lo primero, porque desbloquea todo lo demás.
14. **Registro de faxi en el INTRANT.**
15. **Póliza de responsabilidad civil** a nombre de faxi.
16. **Cuenta de banco de la empresa** para las comisiones (cambiar `COMMISSION_PAY_INFO`).
17. **Twilio**, para SMS a cualquier número.
18. **Supabase de producción**, en plan Pro. Se pega `PRODUCCION_PEGAR.sql` con tu visto bueno y se cargan las variables "Production" en Expo.
19. **Google Play** (cuenta de empresa): prueba cerrada, ficha y capturas.
20. **Apple Developer** (cuenta de empresa): app de iPhone y App Store.

### 🟡 Personas que ayudan
- **Contador:** ITBIS de la comisión ("20 % incluido" o "20 % + ITBIS") y comprobantes fiscales.
- **Abogado dominicano:** revisar los términos y la privacidad antes de publicar.
- **Gestor o abogado:** registro en el INTRANT.
- **Corredor de seguros:** la póliza.

### 🔧 Técnico, más adelante
- Actualizar faxi a la versión 57 de Expo (para probar en iPhone con Expo Go).
- Sentry: crear el proyecto y poner su clave en Expo.

## 📝 Decisiones de la reunión con Virgilio (22-oct) · pendientes de aplicar
- **Comisión: 10 %** (antes 20 %). Falta decidir cómo tratar la prueba FAXI OK, que tiene el 20 % escrito (regla 5): ajustarla para que lea la comisión configurada, o dejar el 20 % solo en faxi-pruebas.
- **Tarifas más atractivas**, sobre todo Premium, SUV y Van. Propuesta para 5 km / 12 min: Económico RD$290 (igual, mínimo RD$150), Confort RD$335, Premium RD$437, SUV RD$484, Van RD$536.
- **Gastos 50/50** entre los socios hasta que faxi sea rentable (agregar al acuerdo de socios).
- **Números de prueba sin SMS** (faxi-pruebas → Auth → Phone → Test numbers): 18094093887 y 18296332695.
- **Hoteles (regla de 200 m):** falta decidir si se quedan, con la lista que dé Virgilio, o si se quita la regla.
- **Prueba de viaje completo** con 2 teléfonos el sábado o domingo, con Virgilio. Ese día: enseñarle el panel y crearle su usuario admin.
- **Producción (Supabase faxi):** el dueño la aprobó. Se hace después de aplicar tarifas y comisión en pruebas y con las 2 pruebas OK.
- **Google Play:** cuenta personal (US$25, verificación de 1 a 3 días). Exige una prueba cerrada con 12 personas durante 14 días, que sirve como piloto.
- **SRL:** cuando la app esté lista. **Cuenta de banco:** unos 2 meses después de arrancar. **Contador:** la mamá del dueño.
- **Hecho:** Google Workspace pagado, clave vieja de Maps borrada.
- **Decidido el 29-oct:** espera de 5 min gratis, peajes sin cobro aparte (recargo opcional del aeropuerto), regla de 200 m se queda, retención de datos (migraciones 016, 017 y 018 aplicadas y probadas en faxi-pruebas).
- **Por decidir:** monto del recargo del aeropuerto y WhatsApp de soporte.
