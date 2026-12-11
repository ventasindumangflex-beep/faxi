# Arreglar el mapa en blanco (Android)

> ✅ **Resuelto el 15-oct-2026:** con la clave nueva `faxi-maps-android-2` el mapa carga en la app de prueba (perfil *preview*). Falta borrar la clave vieja `faxi-maps-android` y, más adelante, agregar la SHA-1 de la app del conductor y la de Google Play.

## Qué sabemos
- El código del mapa está bien: Google Maps en Android, versión recomendada para Expo SDK 54.
- La app **no se cierra** al abrir el mapa. Eso quiere decir que el build sí lleva una clave; lo que pasa es que **Google la rechaza**.
- Quitar temporalmente la restricción de apps ("Ninguno") no cambió nada. Entonces el problema más probable **no es la huella SHA-1**, sino la clave que tiene Expo. Puede ser otra clave (por ejemplo, la de Places), una clave con espacios o comillas pegados, o una clave sin permiso para *Maps SDK for Android*.
- Esa clave además se pegó en un chat, así que hay que cambiarla de todas formas. **Solución: una clave nueva, bien configurada.**

## Lo que ya hace la app (desde el 13-oct-2026)
- Quita espacios y comillas pegados por error a la clave.
- Si en EAS falta la clave o no tiene forma de clave de Google (`AIza…`, 39 caracteres), **el build de Android falla con un mensaje claro** en vez de instalar un mapa en blanco.
- Si el mapa no carga en 15 segundos, sale un **aviso amarillo** sobre el mapa. En el build de desarrollo, el aviso dice que Google está rechazando la clave.

## Pasos (unos 15 minutos más el build)

### 1. Copia la huella SHA-1 de Expo
expo.dev → cuenta **faxi.app** → proyecto **faxi** → menú izquierdo **Credentials** → **Android** → `com.faxi.app` → en el almacén de claves (Keystore) copia **SHA-1 Fingerprint**.

### 2. Crea la clave nueva en Google Cloud
console.cloud.google.com → proyecto **faxi-511103**:
1. ☰ → **APIs y servicios** → **Credenciales** → **+ Crear credenciales** → **Clave de API**.
2. En la ventana que sale, toca **Editar clave de API**.
3. Nombre: `faxi-maps-android-2`.
4. **Restricciones de aplicación** → **Apps para Android** → **Agregar**:
   - Nombre del paquete: `com.faxi.app` (todo en minúsculas)
   - Huella SHA-1: la del paso 1 → **Listo**.
5. **Restricciones de API** → **Restringir clave** → marca **solo "Maps SDK for Android"**. No marques *Maps JavaScript API* ni *Places*.
6. **Guardar**. Luego **Mostrar clave** → copiar. No la pegues en ningún chat.

### 3. Ponla en Expo
expo.dev → **faxi.app** → **faxi** → **Environment variables** → `GOOGLE_MAPS_ANDROID_KEY` → editar:
- Valor: pega la clave nueva, sin espacios ni comillas.
- Entornos: **Development**, **Preview** y **Production**.
- Visibilidad: **Sensitive** → **Save**.

### 4. Nuevo build e instalación
La clave va dentro de la app, así que hace falta un build nuevo. Usa el código nuevo (ver "Actualizar el código en la Mac" en `docs/LANZAMIENTO.md`):
```
cd apps/passenger
npx eas-cli@latest build --profile development --platform android
```
Si el build se detiene con el mensaje `GOOGLE_MAPS_ANDROID_KEY falta o no es una clave de Google`, el paso 3 no quedó bien: revisa el valor y que esté marcado **Development**.

Instala el enlace en el teléfono y abre la app. Google puede tardar hasta 5 minutos en aplicar una clave nueva: si el mapa no sale, cierra la app del todo y ábrela otra vez.

### 5. Resultado
- **Sale el mapa:** listo. Borra en Google Cloud la clave vieja `faxi-maps-android`.
- **Sigue en blanco y aparece el aviso amarillo:** Google sigue rechazando la clave. Manda fotos de:
  1. Google Cloud → APIs y servicios → **Maps SDK for Android** → **Métricas** (gráfico de errores por credencial).
  2. La pantalla de la clave `faxi-maps-android-2` (restricciones; tapa la clave).
  3. Expo → Credentials → Android → SHA-1 (no es secreta).

## Después
- **App del conductor:** cuando exista su build, agrega a esta misma clave otra app Android con `com.faxi.conductor` y la SHA-1 de su proyecto en Expo.
- **Google Play:** tras la primera subida, agrega la SHA-1 de *Integridad de la app → Clave de firma de apps* (Play vuelve a firmar la app con otra clave).

## Claves de API de `faxi-511103` · inventario del 11-dic-2026

Revisado en solo lectura por el agente del navegador. **Ninguna se modificó.**

| Clave | Restricción | Estado |
|---|---|---|
| `faxi-maps-android-2` | Apps Android + 1 API | ✅ Correcta. Es la del mapa |
| `faxi-places` (8-oct) | Solo Places API (New), **sin restricción por app** | ⚠️ Ver abajo |
| `faxi-rutas-servidor` (1-nov) | **32 APIs** | ⚠️ Demasiado ancha |
| `"Copia de faxi-maps-android-2"` (13-oct) | Apps Android + 1 API | 🗑️ Sin uso conocido |

### `faxi-places` · expuesta por diseño

Va dentro de la app del pasajero como `EXPO_PUBLIC_GOOGLE_PLACES_KEY`, y todo lo que empieza por
`EXPO_PUBLIC_` **viaja en claro dentro del paquete**: cualquiera que extraiga el APK puede sacarla
y gastar la cuota de Places. No es un descuido, es cómo funciona Expo.

**Su única defensa real es el tope de 6,000 llamadas al día** que se puso el 11-dic (ver
`docs/GASTOS.md`). Con eso, el daño de una clave robada está acotado a ese tope.

> **A verificar, no comprobado:** entiendo que las restricciones por app Android **no se aplican** a
> las llamadas HTTP a `places.googleapis.com` (solo a los SDK nativos), y la app llama por HTTP
> (`apps/passenger/src/places.ts:13`). Si eso es así, esa restricción **no se puede poner** y la
> cuota es lo único que hay. Conviene confirmarlo en la documentación de Google antes de darlo por
> cierto.

### Dos cosas recomendadas, **sin hacer**

Las dos son cambios de configuración en Google Cloud y necesitan el visto bueno del dueño:

1. **Estrechar `faxi-rutas-servidor` a Routes API únicamente.** Hoy permite 32 APIs. La función que
   la usa solo llama a una: `supabase/functions/route/index.ts:47` (`computeRoutes`). Si esa clave
   se filtrara, hoy abriría 32 puertas en vez de una.
2. **Borrar `"Copia de faxi-maps-android-2"`.** Lleva desde el 13-oct sin uso conocido. Una clave que
   nadie usa es solo superficie de ataque.

### Pendiente del dueño

**Comprobar en Expo que `EXPO_PUBLIC_GOOGLE_PLACES_KEY` contiene la clave `faxi-places`.** No se
puede ver desde el repo: el `.env` no se commitea (regla 4 de `CLAUDE.md`). Si tuviera otra clave
—por ejemplo la del mapa, que está restringida a Maps SDK for Android— el buscador de direcciones
fallaría con error de permisos en cuanto hubiera tráfico real. **Hoy no se nota porque nadie busca
direcciones.** Hay que mirarlo antes del siguiente build.
