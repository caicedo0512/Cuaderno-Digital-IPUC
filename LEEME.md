# Cuaderno de Comités en la nube

Con esta guía tendrás el aplicativo en un enlace web, con tus datos guardados en tu cuenta y disponibles en el PC y el celular.

**Qué hace cada servicio**
- **GitHub:** guarda los archivos del aplicativo y, con GitHub Pages, los publica en un enlace. Es gratis.
- **Firebase:** guarda tus datos (Firestore) y controla quién entra (inicio de sesión con Google). Tiene un plan gratuito suficiente para uso personal.

Cada persona que entre con su cuenta de Google tiene **sus propios datos privados**. Los datos de una cuenta no los ve otra.

---

## Parte 1. Crear el proyecto en Firebase

1. Entra a https://console.firebase.google.com con tu cuenta de Google.
2. **Crear un proyecto** (o "Add project"). Ponle un nombre, por ejemplo `cuaderno-comites`. Google Analytics puedes desactivarlo.
3. En la pantalla principal del proyecto toca el ícono web **`</>`** ("Agregar aplicación web"). Ponle un nombre y registra la app. **No marques** Firebase Hosting por ahora.
4. Te mostrará un bloque llamado `firebaseConfig` con 6 datos (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId). **Déjalo abierto o cópialo.**
5. Menú **Compilación** (Build) → **Authentication** → **Comenzar** → pestaña **Método de acceso** → **Google** → **Habilitar**. Elige tu correo como correo de asistencia y guarda.
6. Menú **Compilación** → **Firestore Database** → **Crear base de datos**. Elige una ubicación cercana (por ejemplo `southamerica-east1`, São Paulo) y **Iniciar en modo de producción**.
7. En Firestore abre la pestaña **Reglas**, borra lo que haya, pega el contenido del archivo `firestore.rules` y toca **Publicar**. Estas reglas son las que protegen tus datos: no las omitas.

## Parte 2. Poner tu configuración en el aplicativo

1. Abre el archivo `index.html` con el Bloc de notas (o cualquier editor).
2. Busca el texto `PEGA_AQUI` (están en una sola línea, cerca del final del archivo).
3. Reemplaza cada `PEGA_AQUI` por el dato correspondiente de tu `firebaseConfig`. Deja las comillas. Ejemplo: `apiKey:"AIzaSy..."`.
4. Guarda el archivo.

**Si solo tienes celular (sin editar archivos):** salta los pasos 1 a 4 de arriba. Sube los archivos tal como están (Parte 3), abre tu enlace, ve a **Respaldo y bitácora** → **Nube y sincronización**, pega el bloque `firebaseConfig` que te muestra Firebase y toca **Guardar configuración**. Esto se hace una vez en cada dispositivo (en el PC y en el celular). Si prefieres que quede en el archivo para todos tus dispositivos, edítalo desde GitHub: abre `index.html` en tu repositorio, toca el lápiz, usa la búsqueda del editor para encontrar `PEGA_AQUI` y reemplaza los valores (en el celular ayuda activar "Sitio de escritorio" en el navegador).

Nota: esos datos de configuración no son secretos. Lo que protege tu información son el inicio de sesión y las reglas de la Parte 1.

## Parte 3. Subirlo a GitHub y publicarlo (sin instalar nada)

1. Crea una cuenta en https://github.com si no la tienes.
2. Toca **New repository**. Nombre: por ejemplo `cuaderno-comites`. Déjalo **Public** (GitHub Pages gratis lo requiere) y crea el repositorio.
3. Toca **uploading an existing file** y arrastra estos archivos: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `firebase.json`, `firestore.rules`, `LEEME.md`. Toca **Commit changes**.
4. Ve a **Settings** → **Pages**. En "Branch" elige `main` y la carpeta `/ (root)`. Guarda.
5. Espera 1 o 2 minutos. Arriba verás el enlace, con esta forma: `https://TU-USUARIO.github.io/cuaderno-comites/`

**Importante:** no subas a GitHub tus archivos de respaldo `.json` ni datos personales. El repositorio es público.

## Parte 4. Autorizar tu enlace en Firebase

Sin este paso, el botón de Google no funcionará desde tu enlace.

1. En Firebase: **Authentication** → **Configuración** (Settings) → **Dominios autorizados**.
2. **Agregar dominio** y escribe `TU-USUARIO.github.io` (solo el dominio, sin `https://` ni la ruta).

## Parte 5. Probarlo

1. Abre tu enlace de GitHub Pages. Toca **Respaldo y bitácora** → **Nube y sincronización** → **Iniciar sesión con Google**.
2. Crea un apunte. Arriba debe aparecer **Nube: al día**.
3. Abre el mismo enlace en tu celular, inicia sesión con la misma cuenta y verás tus datos.
4. Para instalarlo como aplicación: en el celular, menú del navegador → **Agregar a pantalla de inicio** (Chrome: "Instalar aplicación").

**Si ya usabas el archivo anterior:** abre el aplicativo en el mismo navegador donde tenías tus datos antes de iniciar sesión por primera vez. Al entrar, tus datos locales se suben a tu cuenta. Antes, por seguridad, descarga un respaldo desde **Respaldo y bitácora**.

---

## Opción B. Publicar con Firebase Hosting (en lugar de GitHub Pages)

Necesita instalar Node.js (https://nodejs.org) y usar la terminal.

1. `npm install -g firebase-tools`
2. `firebase login`
3. En la carpeta con estos archivos: `firebase use --add` (elige tu proyecto) y luego `firebase deploy`.
4. El enlace será `https://TU-PROYECTO.web.app`. Ese dominio ya viene autorizado en Authentication.

Puedes usar GitHub solo para guardar el código y Firebase Hosting para publicarlo.

---

## Cómo funciona la sincronización (y sus límites)

- Los datos se guardan primero en el dispositivo, así que el aplicativo funciona sin internet. Al volver la conexión, se sincronizan solos.
- Si editas el mismo registro en dos equipos a la vez, **gana el último cambio guardado**. No es un editor en tiempo real compartido.
- Si cambias de cuenta de Google en un mismo dispositivo, los datos de la cuenta anterior se guardan aparte en el navegador y se cargan los de la nueva.
- Cerrar sesión no borra los datos del dispositivo.
- Este esquema es para uso personal. Para que varias personas editen **los mismos** datos de un comité se necesita otra estructura (espacios compartidos), que no está incluida.
- Haz respaldos de vez en cuando desde **Respaldo y bitácora**: son tu copia de seguridad independiente.
- Cuotas gratuitas de Firebase: sobran para uso personal. Si algún día las superas, Firebase te avisa antes de cobrar.
