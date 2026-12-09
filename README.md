# FidTV Live — lista de canales y actualizaciones

Este repositorio es público a propósito: la app (Samsung Tizen y Android TV) lee estos archivos sin contraseña.

| Archivo | Para qué sirve | Link que usa la app |
|---|---|---|
| `channels.json` | Lista de canales (Samsung y Android) | https://raw.githubusercontent.com/mrsolutionz/fidtv-live/main/channels.json |
| `version.json` | Última versión del APK de Android | https://raw.githubusercontent.com/mrsolutionz/fidtv-live/main/version.json |
| `apk/FidTVLive-androidtv.apk` | El APK para Android TV / TV box | https://raw.githubusercontent.com/mrsolutionz/fidtv-live/main/apk/FidTVLive-androidtv.apk |

## Cambiar los canales (no hace falta compilar nada)

1. Editá `channels.json` (en GitHub: abrí el archivo → ícono del lápiz → "Commit changes").
2. Cada canal tiene este formato:
   ```json
   { "name": "Telefuturo (Pyg)", "url": "https://...", "logo": "TELEFUTURO.jpg" }
   ```
   - `logo` puede ser un link completo (`https://...png`) o un nombre de archivo; los nombres se completan con `logoBase`, arriba del archivo.
   - Opcional: `"referer": "https://pagina-del-canal/"` para señales que lo piden.
   - La sección sale del sufijo entre paréntesis al final del nombre, por ejemplo `(Pyg)`:
     `Pyg` Paraguay · `Arg` Argentina · `Bra` Brasil · `Chi` Chile · `Mex` México · `Per` Perú · `Col` Colombia ·
     `Uru` Uruguay · `Lat` Latinoamérica · `Esp` España · `Ent` Entretenimiento · `Nov` Novelas · `Doc` Documentales ·
     `Inf` Infantil · `Dep` Deportes · `Not` Noticias · `Nus` Noticias EE.UU. · `Mus` Música · `Int` Internacional.
   - El orden dentro de cada sección es el orden del archivo.
3. Las teles toman la lista nueva la próxima vez que se abre la app (aparece el aviso "Lista actualizada").

Cuidado: si el archivo queda mal escrito (falta una coma, un corchete, o un canal sin `name`/`url`), la app lo ignora
y sigue usando la última lista buena que tenía guardada. Antes de guardar podés validarlo en https://jsonlint.com.
GitHub puede tardar hasta ~5 minutos en servir el archivo nuevo.

## Publicar una versión nueva del APK

1. En `app/build.gradle.kts` subí `versionCode` (por ejemplo de 3 a 4) y `versionName` (por ejemplo `1.2.1`).
   El `versionCode` siempre tiene que ser mayor que el anterior.
2. Compilá el release firmado **con el mismo keystore** (`fidtv-release.jks`). Con otra firma, Android no deja instalar encima.
3. Reemplazá `apk/FidTVLive-androidtv.apk` con el APK nuevo.
4. Editá `version.json`:
   ```json
   {
     "versionCode": 4,
     "versionName": "1.2.1",
     "apkUrl": "https://raw.githubusercontent.com/mrsolutionz/fidtv-live/main/apk/FidTVLive-androidtv.apk",
     "notes": "Qué cambió (se muestra en el aviso)"
   }
   ```
   Subí primero el APK y después `version.json`, así nadie recibe el aviso antes de que el APK esté listo.
5. Las apps Android consultan `version.json` al abrirse (como máximo cada 6 horas). Si el `versionCode` es mayor que el
   instalado, muestran "Hay una nueva versión X. ¿Actualizar ahora?"; con **Actualizar** bajan el APK y abren el instalador.

La Samsung (Tizen) no se actualiza sola: para cambios de la app hay que reinstalar el `.wgt`, pero la lista de canales sí la toma de acá.

## La primera vez en cada Android

En la primera actualización, Android pide permitir que **FidTV Live** instale apps ("Instalar apps desconocidas" /
"Permitir de esta fuente"). La app abre esa pantalla sola; activalo, volvé con Atrás y se abre el instalador.
Android siempre pide confirmar la instalación con un toque.
