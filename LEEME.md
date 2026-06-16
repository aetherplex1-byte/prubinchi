# Subtexto (version GEMINI gratis) - Guia para publicarlo

Esta carpeta usa la IA de Google Gemini, que tiene una capa GRATUITA.
Ya esta lista para subir a Vercel. Sigue los pasos en orden.

---

## QUE HAY EN ESTA CARPETA

- index.html       -> la pagina web (lo que ve el usuario)
- api/analizar.js  -> el servidor oculto que habla con Gemini de forma segura
- package.json     -> configuracion tecnica (no lo toques)
- .env.example     -> ejemplo de donde va tu llave secreta
- LEEME.md         -> este archivo

---

## PASO 1 - Consigue tu llave GRATIS de Gemini

1. Entra a:  https://aistudio.google.com/apikey
   (es Google AI Studio; inicia sesion con tu cuenta de Google)
2. Pulsa el boton "Create API key" / "Crear clave de API".
3. Si te pide elegir o crear un proyecto, acepta el que sale por defecto.
4. Copia la llave que aparece y GUARDALA en un lugar seguro.

Notas importantes:
- La capa gratis tiene limites por minuto y por dia. Para una app que esta
  empezando, alcanza. Si creces mucho, tendras que activar facturacion.
- NUNCA pegues esta llave dentro del HTML ni la compartas. Solo va en el
  panel de Vercel (Paso 3).

---

## PASO 2 - Sube los archivos a Vercel

Opcion mas facil (con GitHub):

1. Crea cuenta en https://github.com
2. Crea un repositorio nuevo (boton "New").
3. Sube TODOS los archivos de esta carpeta al repositorio
   (puedes arrastrarlos en "uploading an existing file").
4. Crea cuenta en https://vercel.com (puedes entrar con tu GitHub).
5. En Vercel: "Add New..." -> "Project" -> elige tu repositorio.
6. Vercel detecta todo solo. NO cambies nada todavia. Pulsa "Deploy".

Opcion sin GitHub:

1. Instala Node.js desde https://nodejs.org
2. Abre la terminal dentro de esta carpeta y escribe:  npx vercel
3. Acepta las preguntas por defecto.

---

## PASO 3 - Pon tu llave secreta en Vercel

1. En Vercel, entra a tu proyecto -> "Settings" -> "Environment Variables".
2. Anade una variable:
   - Name (nombre):  GEMINI_API_KEY
   - Value (valor):  pega aqui tu llave de Gemini
3. Guarda.
4. Ve a "Deployments" y pulsa "Redeploy" para que tome la llave.

Listo: la IA ya funciona para CUALQUIER persona que entre, y tu llave queda
oculta en el servidor.

---

## PASO 4 - Pruebalo

Vercel te da un enlace tipo  https://subtexto.vercel.app
Abrelo, pega un mensaje y comprueba que da resultados.
Si da error, casi siempre es porque:
  - falta la llave -> repite el Paso 3, y no olvides "Redeploy"
  - superaste el limite gratis del minuto -> espera un momento y reintenta

---

## PASO 5 (opcional) - Tu propio dominio

1. Compra un dominio (Namecheap, etc.): por ejemplo subtexto.app
2. En Vercel: proyecto -> "Settings" -> "Domains" -> anade tu dominio y
   sigue las instrucciones.

---

## SOBRE LOS USOS GRATIS Y EL RECARGAR LA PAGINA

OJO: en esta version, el contador de "3 usos gratis" vive en el navegador.
Si el usuario recarga, vuelve a tener 3. Esto esta bien para LANZAR y validar,
pero no protege ingresos. Cuando quieras cobrar de verdad necesitaras cuentas
de usuario + control en el servidor (pidemelo y lo montamos).

---

## SOBRE COBRAR (Stripe)

El boton de pago esta SIMULADO por ahora (activa Pro sin cobrar de verdad).
Cuando quieras cobrar: se crea cuenta en https://stripe.com, se conectan tus
3 planes y se anaden dos archivos mas en /api. Pidemelo cuando lo necesites.

---

## CUANTO CUESTA TENERLO ONLINE

- Vercel: gratis para empezar.
- Gemini: gratis dentro de los limites de la capa gratuita.
- Dominio: ~10-15 USD al ano (opcional).

Empieza gratis, comparte en TikTok, y solo cuando crezca te preocupas por
limites y por cobrar.
