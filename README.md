# Mis Finanzas

Dashboard financiero personal: ahorros, gastos, servicios, suscripciones, coche, impuestos, tarjetas de crédito y presupuesto. Es una sola página web (HTML) que guarda tus datos **en tu propia base de datos de Firebase**, así que solo tú los ves y se sincronizan entre tu computadora y tu celular.

> ¿Quieres verla primero sin instalar nada? Abre **`docs/demo.html`** en tu navegador. No pide login y guarda los datos de prueba solo en ese navegador.

## Qué incluye

- **Ahorros**: saldo mensual por cuenta (bancos, fintechs, sofipos), crecimiento mes a mes y en el año, gráficas, cálculo de rendimientos (diario, mensual, anual) por cuenta, y registro mensual de tu Afore.
- **Ingresos y Gastos**: categorías y subcategorías editables, filtro por mes, comparativo mensual, tendencia por subcategoría e importación desde Excel.
- **Servicios y Suscripciones**: pagos recurrentes por mes.
- **Coche**: pagos y totales.
- **SAT**: declaraciones anuales y mensuales (ISR, pagado, acuse).
- **TDC**: tus tarjetas de crédito.
- **Presupuesto**: límite por subcategoría con semáforo (verde, amarillo, rojo) y sugerencia de límites según tu historial.
- **Selector de año**: cada año se guarda aparte. Cambias de 2026 a 2027 sin perder nada.
- **Respaldo**: botón para descargar todos tus datos en un archivo JSON.
- Funciona bien en el celular.

Todo es en pesos mexicanos y en español.

---

## Cómo ponerla a andar (de inicio a fin)

Tiempo aproximado: 30 a 40 minutos la primera vez. No necesitas saber programar, solo seguir los pasos en orden.

**Lo que necesitas antes de empezar:**
- Una cuenta de Google (Gmail).
- Una computadora con Windows, Mac o Linux.
- [Node.js](https://nodejs.org) instalado (descarga la versión "LTS").
- Un editor de texto (el Bloc de notas sirve; mejor [VS Code](https://code.visualstudio.com)).

### Paso 1. Descarga el código

1. En esta página de GitHub, pulsa el botón verde **Code → Download ZIP**.
2. Descomprime el ZIP en una carpeta que recuerdes (por ejemplo `Documentos/mi-finanzas`).

### Paso 2. Crea tu proyecto de Firebase

Firebase es el servicio gratuito de Google donde se guardarán tus datos y donde vivirá tu cuenta de acceso.

1. Entra a <https://console.firebase.google.com> con tu cuenta de Google.
2. Pulsa **Crear un proyecto** (o *Add project*).
3. Ponle un nombre, por ejemplo `mis-finanzas`. Pulsa **Continuar**.
4. Google Analytics: puedes **desactivarlo** (no hace falta). Pulsa **Crear proyecto** y espera a que termine.

### Paso 3. Registra la app web y copia tu configuración

1. Dentro de tu proyecto, en la pantalla de inicio, pulsa el ícono **`</>`** (*Web*).
2. Ponle un nombre (por ejemplo `mis-finanzas-web`). **No** marques "Firebase Hosting" por ahora. Pulsa **Registrar app**.
3. Te mostrará un bloque de código con `const firebaseConfig = { ... }`. **Copia solo lo que está entre las llaves** (apiKey, authDomain, projectId, etc.). Déjalo abierto o pégalo en un archivo temporal.

### Paso 4. Pega tu configuración en la app

1. Abre con tu editor de texto el archivo **`docs/index.html`**.
2. Busca (Ctrl+F) la palabra `firebaseConfig`. Verás un bloque con valores como `PEGA_AQUI_TU_API_KEY`.
3. Reemplaza esos valores por los que copiaste en el paso 3. Respeta las comillas y las comas. Debe quedar así (con tus datos):

```js
const firebaseConfig = {
  apiKey: "AIza...tu-clave...",
  authDomain: "mis-finanzas-xxxxx.firebaseapp.com",
  projectId: "mis-finanzas-xxxxx",
  storageBucket: "mis-finanzas-xxxxx.firebasestorage.app",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef123456"
};
```

4. Guarda el archivo.

> La `apiKey` de Firebase no es una contraseña: solo identifica tu proyecto. Lo que protege tus datos son tu login y las reglas del paso 6.

### Paso 5. Activa el login

1. En Firebase, menú izquierdo: **Compilación (Build) → Authentication → Comenzar**.
2. Pestaña **Método de acceso (Sign-in method)** → elige **Correo electrónico/contraseña** → actívalo → **Guardar**.
   (Opcional: activa también **Google** si quieres entrar con tu cuenta de Google.)
3. Pestaña **Usuarios (Users) → Agregar usuario**. Escribe tu correo y una contraseña. **Ese será tu acceso a la app.**

> La app no tiene pantalla de "crear cuenta". Los usuarios se crean aquí, en la consola de Firebase.

### Paso 6. Crea la base de datos y protégela

1. Menú izquierdo: **Compilación → Firestore Database → Crear base de datos**.
2. Elige la ubicación más cercana a ti (por ejemplo `nam5 (us-central)`). Esto no se puede cambiar después.
3. Elige **Iniciar en modo de producción** y pulsa **Crear**.
4. Ve a la pestaña **Reglas (Rules)**. Borra todo lo que haya y pega esto:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

5. Pulsa **Publicar**.

Estas reglas hacen que cada usuario solo pueda ver y editar sus propios datos. **No uses nunca** reglas con `allow read, write: if true;`: dejarían tus datos abiertos a cualquiera.

### Paso 7. Publica tu app en internet

Así podrás abrirla desde cualquier lugar, incluido tu celular.

1. Abre una terminal dentro de la carpeta del proyecto (en Windows: clic derecho en la carpeta → *Abrir en Terminal*).
2. Instala las herramientas de Firebase (una sola vez):
   ```
   npm install -g firebase-tools
   ```
3. Inicia sesión con tu cuenta de Google:
   ```
   firebase login
   ```
4. Abre el archivo **`.firebaserc`** (es un archivo oculto; con VS Code lo ves fácil) y cambia `TU-PROJECT-ID` por el **ID de tu proyecto** (es el `projectId` del paso 3).
5. Publica:
   ```
   firebase deploy --only hosting
   ```
6. Al terminar te mostrará una dirección parecida a `https://tu-project-id.web.app`. **Esa es tu app.** Ábrela, entra con el correo y la contraseña del paso 5, y guárdala como favorito o agrégala a la pantalla de inicio de tu celular.

> En Windows, al final de algunos comandos puede aparecer un mensaje como `Assertion failed ... UV_HANDLE_CLOSING`. Es un detalle conocido de Node: ignóralo si el comando ya terminó bien.

### Paso 8. Úsala

1. **Ahorros** → botón **⚙ Fintechs**: agrega tus cuentas (por ejemplo "Mi banco", "Nu"). Después captura el saldo de cada mes en la tabla.
2. **Ahorros → Cálculo de Rendimientos**: agrega tus sofipos o cuentas con rendimiento, con su monto máximo, su % anual y su saldo actual.
3. **Ingresos y Gastos**: agrega gastos con el botón de nuevo registro, o importa un Excel (`.xlsx`) con estas 7 columnas en la fila 1 como encabezado y los datos desde la fila 2:
   `Fecha | Cuenta | Categoría | Subcategoría | Nota | Monto | Tipo`
   (en *Tipo* pon `Gastos` o `Ingreso`). Al importar, se reemplazan solo los meses que vienen en el archivo.
4. **Presupuesto**: pon límites por subcategoría. Con "Sugerir límites" se llenan según tu promedio histórico. Puedes excluir subcategorías que no quieras controlar.
5. Arriba a la derecha está el **selector de año**.

---

## Cómo actualizar la app cuando haya una versión nueva

1. Abre el `index.html` nuevo y copia tu bloque `firebaseConfig` del paso 4 dentro de él (o copia el bloque nuevo sobre tus valores).
2. Reemplaza `docs/index.html` con el archivo nuevo.
3. En la terminal, dentro de la carpeta: `firebase deploy --only hosting`.

Tus datos no se tocan: viven en Firebase, no en el archivo.

## Respaldos

En el menú lateral hay un botón **⬇ Respaldo**. Descarga un archivo JSON con todos tus datos. Hazlo de vez en cuando y guárdalo en un lugar privado. **Ese archivo contiene tu información financiera: no lo subas a GitHub ni lo compartas.**

## Seguridad

- No compartas tu correo y contraseña de la app.
- No cambies las reglas de Firestore por unas más abiertas.
- Opcional: en [Google Cloud Console](https://console.cloud.google.com/apis/credentials) (mismo proyecto), abre tu clave de API de navegador y, en *Restricciones de la aplicación*, elige **Sitios web** y agrega tu dirección (`tu-project-id.web.app/*` y `tu-project-id.firebaseapp.com/*`). Prueba el login después de guardar.
- Si algún día subes tu propia copia (con tu `firebaseConfig`) a GitHub, no pasa nada grave por la clave, pero no subas tu carpeta con respaldos ni capturas de tus datos.

## Problemas comunes

| Qué ves | Qué hacer |
|---|---|
| En la pantalla de login sale un aviso rojo "Falta configurar Firebase" | No pegaste tu `firebaseConfig` en `docs/index.html`, o no volviste a publicar después de pegarlo (paso 4 y 7). |
| "auth/invalid-credential" o "usuario no encontrado" | Todavía no creaste el usuario en Authentication → Usuarios (paso 5), o la contraseña no coincide. |
| "Missing or insufficient permissions" | Las reglas de Firestore no están publicadas o están mal copiadas (paso 6). |
| "auth/unauthorized-domain" al entrar con Google | En Authentication → Configuración → Dominios autorizados, agrega la dirección desde donde abres la app. |
| `firebase: command not found` | Cierra y vuelve a abrir la terminal después de instalar. Revisa que Node.js esté instalado. |
| Cambié algo y no se ve | Recarga con Ctrl+Shift+R. En el celular, borra los datos del sitio o ábrela en una pestaña privada. |
| "Gastos no se cargó bien: recarga la página" | No se pudo leer tu base de datos (internet o permisos). La app bloquea el guardado para no borrar tus datos. Recarga y revisa tu conexión. |

## Costos

Firebase tiene un plan gratuito (Spark). Para uso personal normalmente alcanza de sobra, pero los límites los define Google y pueden cambiar. Revísalos en <https://firebase.google.com/pricing>.

## Notas

- Es un proyecto personal, sin garantía. Úsalo bajo tu propia responsabilidad y no sustituye asesoría financiera, contable ni fiscal.
- La sección SAT es un registro de tus declaraciones; no sustituye a tu contador ni presenta nada por ti.
