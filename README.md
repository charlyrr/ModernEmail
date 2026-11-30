<p align="center">
  <img src=".github/modernmail/icon.svg" width="96" alt="ModernMail">
</p>

<h1 align="center">ModernMail</h1>

<p align="center">
  <b>A modern, elegant email app for Android, built on FairEmail.</b><br>
  <b>Un cliente de correo moderno y elegante para Android, basado en FairEmail.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/charlyrr/ModernEmail?label=release&color=0a66e4"></a>
  <a href="LICENSE"><img alt="License: GPL v3" src="https://img.shields.io/badge/license-GPLv3-0a66e4"></a>
  <img alt="Android 6.0+" src="https://img.shields.io/badge/Android-6.0%2B-0a66e4">
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#español">Español</a>
</p>

<p align="center">
  <img src=".github/modernmail/screenshot-inbox.png" width="23%" alt="Inbox, Aire theme / Bandeja, tema Aire">
  <img src=".github/modernmail/screenshot-message.png" width="23%" alt="Reading a message / Leyendo un correo">
  <img src=".github/modernmail/screenshot-dark.png" width="23%" alt="Dark mode / Modo oscuro">
  <img src=".github/modernmail/screenshot-glass.png" width="23%" alt="Glass theme with an undo notice / Tema Cristal con aviso de deshacer">
</p>
<p align="center"><sub>Screenshots use example data · Las capturas usan datos de ejemplo</sub></p>

---

## English

**ModernMail** is [FairEmail](https://github.com/M66B/FairEmail) — the open source, privacy-friendly
email app by Marcel Bokhorst — with a new face. The engine is the same: multiple accounts, unified
inbox, privacy protections, encryption, rules and offline use. The interface is redesigned to be
clean, calm and consistent.

> ModernMail is an **unofficial, modified version** of FairEmail. It is not endorsed or supported by
> FairEmail's author: please do not contact him about problems with this version.

### Highlights

- **"Aire" design** in light, dark and black: a very light grey background, rounded white blocks and
  a single accent color.
- **Four themes**: Aire, Violet, Professional and **Glass**, with frosted-glass floating buttons
  (real blur on Android 12+). Each theme applies matching display settings, which you can still
  change in Settings.
- **A calm inbox**: large title with the unread count, two light filter chips (Unread, Starred),
  messages grouped by day in rounded blocks, rows of equal height with an unread dot and a pastel
  account label, and a single round compose button.
- **Comfortable reading**: prominent subject, sender block, attachments as cards, a floating action
  bar and a round reply button.
- **Floating notices**: "Undo" and other messages appear as a floating card, with a thin line that
  counts down the time left to undo.
- **Polished details**: smooth transitions, rounded menus and dialogs, cleaner notifications, and
  content drawn behind a transparent navigation bar.
- **Google-free**: built from FairEmail's F-Droid variant, without Google Play Services or any other
  proprietary Google component. Google and Gmail accounts can still be added if you want.

### Install and update

1. Download the APK from [Releases](../../releases/latest).
2. To stay up to date, use [Obtainium](https://github.com/ImranR98/Obtainium) and add this
   repository's address: it will let you know about every new version.

ModernMail uses the package name `eu.faircode.email.modern`, so it can be installed next to the
official FairEmail. Every version is signed with the same key, so updates install over the
previous one.

### Staying in sync with FairEmail

- Every change on `master` is built and published automatically.
- Once a week an automated workflow brings in FairEmail's latest changes and merges them with
  ModernMail's design. If everything fits, a new version is published; if a change clashes with
  ModernMail's code, the workflow stops so it can be resolved by hand.

### Known limitations

- Google and Microsoft sign-in (OAuth) is tied to the official app and its signature; for those
  accounts you may need an app password.
- The compose and settings screens keep FairEmail's structure, with the new styles.

### Build

```
./gradlew assembleFdroidRelease
```

You need a `keystore.properties` file with your own signing key, as in FairEmail.

### License and credits

ModernMail is released under the [GNU GPL v3](LICENSE), the same license as FairEmail.
Copyright © 2018–2026 Marcel Bokhorst for FairEmail. ModernMail's changes are released under the
same license and their complete source code is in this repository. FairEmail's original
documentation is in [its repository](https://github.com/M66B/FairEmail).

---

## Español

**ModernMail** es [FairEmail](https://github.com/M66B/FairEmail), la aplicación de correo de código
abierto y respetuosa con la privacidad de Marcel Bokhorst, con una cara nueva. El motor es el mismo:
varias cuentas, bandeja unificada, protección de la privacidad, cifrado, reglas y funcionamiento sin
conexión. La interfaz está rediseñada para ser limpia, tranquila y coherente.

> ModernMail es una **versión modificada y no oficial** de FairEmail. No cuenta con el respaldo ni el
> soporte de su autor: por favor, no le pidas ayuda a él por problemas de esta versión.

### Lo más destacado

- **Diseño "Aire"** en claro, oscuro y negro: fondo gris muy claro, bloques blancos redondeados y un
  único color de acento.
- **Cuatro temas**: Aire, Violeta, Profesional y **Cristal**, con botones flotantes de cristal
  esmerilado (desenfoque real en Android 12 o superior). Cada tema aplica los ajustes de
  visualización que lo acompañan, que después se pueden cambiar en Ajustes.
- **Una bandeja tranquila**: título grande con el número de no leídos, dos chips ligeros para
  filtrar (No leídos, Destacados), correos agrupados por día en bloques redondeados, filas de alto
  uniforme con punto de no leído y etiqueta pastel de la cuenta, y un único botón redondo de
  redactar.
- **Lectura cómoda**: asunto destacado, bloque del remitente, adjuntos como tarjetas, barra flotante
  de acciones y botón redondo de responder.
- **Avisos flotantes**: "Deshacer" y el resto de avisos aparecen en una tarjeta flotante, con una
  línea fina que marca el tiempo que queda para deshacer.
- **Detalles cuidados**: transiciones suaves, menús y diálogos redondeados, notificaciones más
  limpias y contenido que se dibuja por detrás de una barra de navegación transparente.
- **Sin Google**: se compila a partir de la variante para F-Droid de FairEmail, sin Google Play
  Services ni ningún otro componente propietario de Google. Las cuentas de Google o Gmail se pueden
  seguir añadiendo si quieres.

### Instalar y actualizar

1. Descarga el APK desde [Releases](../../releases/latest).
2. Para tenerla siempre al día, usa [Obtainium](https://github.com/ImranR98/Obtainium) y añade la
   dirección de este repositorio: te avisará de cada versión nueva.

ModernMail usa el identificador `eu.faircode.email.modern`, así que puede convivir con la FairEmail
oficial en el mismo teléfono. Todas las versiones van firmadas con la misma clave, de modo que cada
actualización se instala encima de la anterior.

### Cómo se mantiene al día con FairEmail

- Cada cambio en la rama `master` se compila y se publica automáticamente.
- Una vez por semana, un proceso automático trae las novedades de FairEmail y las fusiona con el
  diseño de ModernMail. Si todo encaja, publica una versión nueva; si algún cambio choca con el
  código de ModernMail, el proceso se detiene para resolverlo a mano.

### Limitaciones conocidas

- El inicio de sesión con Google o Microsoft (OAuth) está ligado a la aplicación oficial y a su
  firma; en esas cuentas puede hacer falta una contraseña de aplicación.
- Las pantallas de redactar y de ajustes conservan la estructura de FairEmail, con los estilos
  nuevos.

### Compilar

```
./gradlew assembleFdroidRelease
```

Hace falta un archivo `keystore.properties` con una clave de firma propia, como en FairEmail.

### Licencia y créditos

ModernMail se distribuye bajo la licencia [GNU GPL v3](LICENSE), la misma que FairEmail.
Copyright © 2018-2026 Marcel Bokhorst por FairEmail. Las modificaciones de ModernMail se publican
bajo la misma licencia y su código fuente completo está en este repositorio. La documentación
original de FairEmail está en su [repositorio](https://github.com/M66B/FairEmail).
