# Publicar ModernMail en IzzyOnDroid y en F-Droid

ModernMail ya cumple lo que piden las dos tiendas:

- Es software libre (GPL v3) y todo su código está en este repositorio.
- No contiene ningún componente propietario de Google, de Firebase ni de las tiendas de Google o
  Amazon (comprobado en el APK de la versión 1.3.59).
- Cada versión queda etiquetada en el repositorio (`vX.Y.Z`) con su número de versión escrito en el
  código, que es como F-Droid compila las apps.
- La ficha de la tienda (textos en inglés y español, icono, imagen de cabecera y capturas) está en
  `fastlane/metadata/android/`, que es donde la buscan las dos tiendas.

Para IzzyOnDroid hace falta una cuenta de **Codeberg** y para F-Droid una de **GitLab** (las dos
gratuitas).

Datos que te pueden pedir:

| Dato | Valor |
|---|---|
| Nombre | ModernMail |
| Identificador (package) | `eu.faircode.email.modern` |
| Código fuente | https://github.com/charlyrr/ModernEmail |
| Licencia | GPL-3.0-only |
| APK | https://github.com/charlyrr/ModernEmail/releases |
| Huella SHA-256 del certificado de firma | `3ee6f17a355a14a95251641d084158907312e43587950db387fc3083b6766898` |

---

## 1. IzzyOnDroid (la más rápida)

IzzyOnDroid distribuye **nuestros propios APK de GitHub, con nuestra firma**: quien la instale desde
ahí puede seguir actualizando también desde GitHub u Obtainium, y viceversa.

IzzyOnDroid **ya no recibe solicitudes en GitLab**: ahora están en **Codeberg**, así que para esta
tienda hace falta una cuenta de Codeberg (gratuita): https://codeberg.org/user/sign_up

1. Entra en https://codeberg.org/IzzyOnDroid/repodata/issues/new
2. Si te ofrece varias plantillas, elige la de **solicitud de inclusión de una app** (*inclusion
   request* o *app request*) y rellena sus campos con los datos de la tabla de arriba. Si no hay
   plantilla, pon como título `Inclusion request: ModernMail` y pega este texto:

```
App: ModernMail
Package name: eu.faircode.email.modern
Source code: https://github.com/charlyrr/ModernEmail
License: GPL-3.0-only
APKs: https://github.com/charlyrr/ModernEmail/releases (one APK attached to each GitHub release)
Signing certificate SHA-256: 3ee6f17a355a14a95251641d084158907312e43587950db387fc3083b6766898

ModernMail is a modified version of FairEmail (GPLv3) with a redesigned, cleaner interface:
a new "Aire" design, four themes (one with frosted-glass floating buttons), filter chips and
floating notices. Everything else is FairEmail.

It is built from FairEmail's F-Droid flavor, so the APK contains no Google Play Services,
Firebase or any other proprietary component. It uses its own package name and can be installed
next to FairEmail.

Note on versionCode: ModernMail keeps FairEmail's versionCode, because FairEmail's settings
migrations depend on it. ModernMail releases made between two FairEmail versions share the same
versionCode; the versionName (1.3.N) changes with every release.

Fastlane metadata (English and Spanish, icon, feature graphic and screenshots) is available in
fastlane/metadata/android. The APK is about 30 MB.
```

3. Envía la solicitud y estate atento a las respuestas: suelen revisar en pocos días y a veces
   hacen alguna pregunta o piden un pequeño cambio. Si es así, cópiame el mensaje y lo preparo.

---

## 2. F-Droid (el repositorio oficial)

F-Droid **compila la app él mismo** a partir de las etiquetas del repositorio y la **firma con su
propia clave**. Eso implica:

- La ModernMail de F-Droid y la de GitHub, Obtainium o IzzyOnDroid tienen firmas distintas: para
  pasar de una a otra hay que desinstalar y volver a instalar. Antes, exporta la configuración
  desde Ajustes → Copia de seguridad.
- F-Droid publica una actualización cuando sube el número interno de versión, que es el de
  FairEmail. En la práctica, F-Droid se actualiza cada vez que FairEmail saca versión (cada una o
  dos semanas), con todos los cambios de ModernMail acumulados hasta ese momento.
- La revisión es manual: puede tardar de semanas a meses.

Hay dos formas de pedirlo:

### Opción A: solicitud sencilla (más lenta)

1. Entra en https://gitlab.com/fdroid/rfp/-/issues/new
2. Título: `ModernMail`. Pega el mismo texto que para IzzyOnDroid y añade al final:

```
A ready-to-use build recipe (based on FairEmail's own recipe in fdroiddata) is available at:
https://github.com/charlyrr/ModernEmail/blob/master/.github/modernmail/fdroid/eu.faircode.email.modern.yml
```

3. Un voluntario de F-Droid la recogerá cuando pueda.

### Opción B: proponer la receta directamente (más rápida)

1. Entra en https://gitlab.com/fdroid/fdroiddata y pulsa **Fork** para tener tu copia.
2. En tu copia, crea el archivo `metadata/eu.faircode.email.modern.yml` con el contenido de
   [`eu.faircode.email.modern.yml`](eu.faircode.email.modern.yml) (está en esta misma carpeta).
3. Guárdalo en una rama nueva y abre una **Merge Request** hacia `fdroid/fdroiddata`. Como
   descripción, pega el texto de la opción A.
4. Las pruebas automáticas de F-Droid compilarán la app. Si algo falla o los revisores piden
   cambios (por ejemplo, otro identificador), cópiame el mensaje y lo resuelvo.
