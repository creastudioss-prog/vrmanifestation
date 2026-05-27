# Realización · VR

Una experiencia para **habitar tu yo ya realizado**. No lo imaginas: lo vives.
Penthouse de lujo, ciudad encendida tras el ventanal, tu voz del futuro recibiéndote.

## Cómo verlo

### En el Quest (la forma real)
1. Despliega en Railway (te da HTTPS, que el Quest necesita para VR).
2. Abre el **navegador del Quest** y entra al link de Railway.
3. Pulsa **Entrar**, luego el icono de gafas abajo a la derecha.
4. Estás dentro. Quédate. Respira. Vívelo.

### En PC o móvil (vista previa)
- Solo abre el link. En el móvil, muévelo para mirar alrededor ("magic window").

## Deploy (tu flujo: GitHub → Railway)
1. Sube esta carpeta a un repo en GitHub (`creastudioss-prog`).
2. En Railway: **New Project → Deploy from GitHub repo** → elige el repo.
3. Railway detecta Node, corre `npm start`. Listo. Copia el dominio HTTPS.

No requiere instalar nada local. El servidor (`server.js`) no tiene dependencias.

## Personalizar las afirmaciones
Están en `index.html`, en el array `this.script` dentro del componente `experience`.
Cada línea: `{ t: milisegundos, text: "lo que tu yo realizado dice" }`.
Edita el texto, los tiempos, o agrega más. Es tu voz.

## Próximas fases (cuando quieras)
- Viajar entre penthouse / casa de playa / sala de mando.
- Tu voz real grabada en vez de la sintética del navegador.
- Pantallas con tus empresas tech impactando en vivo.
- Música ambiente cinemática.
