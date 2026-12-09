# Qüizzy

## El Gabinete de las Ideas

Juego educativo interactivo sobre **el arte en la filosofía**. Qüizzy combina preguntas, salas temáticas, comodines y recompensas para aprender jugando.

## Jugar en línea

- **[Abrir Qüizzy](https://brisgregorio.github.io/quizzy/)**
- [Abrir directamente `index.html`](https://brisgregorio.github.io/quizzy/index.html)

## Características

- Registro e inicio de sesión locales con contraseñas protegidas mediante PBKDF2 y Web Crypto API.
- 20 preguntas originales en cuatro salas temáticas.
- Opciones de respuesta aleatorias, puntuación, rachas, monedas e insignias.
- Tienda e inventario persistente de comodines: duplicar puntos, tiempo extra, protección, eliminar respuesta, pista y palabra clave.
- Enfriamientos de compra y uso por comodín.
- Biblioteca de repaso y resultados finales.
- Música y efectos sintetizados con Web Audio API.
- Interfaz responsive para computadoras, tabletas y teléfonos.
- Datos de cuentas guardados en `localStorage` del navegador actual; no se sincronizan entre dispositivos.

## Reglas principales

- Cada partida recorre cuatro salas de cinco preguntas.
- Un acierto suma 100 puntos, hasta 75 puntos por rapidez y una bonificación por racha.
- Los aciertos entregan 10 monedas, más 5 monedas cuando la racha es de al menos tres.
- Un error o el tiempo agotado resta 30 puntos. La protección evita esta penalización para un error.
- La puntuación no puede ser negativa.
- El comodín **Duplicar puntos** duplica todos los puntos obtenidos por un acierto en esa pregunta, incluidos los bonos; no duplica monedas.
- Se pueden usar hasta tres comodines en una pregunta mientras corre el temporizador.
- Tras comprar un tipo de comodín, su compra queda bloqueada durante las siguientes cinco preguntas respondidas. Cada comodín usado también tiene su propio enfriamiento de cinco preguntas.

## Tecnologías

- HTML5
- CSS3
- JavaScript
- `localStorage`
- Web Crypto API para el hash de contraseñas
- Web Audio API para música y efectos

No se necesitan dependencias, servidor de aplicaciones ni archivos de audio externos. La tipografía se carga desde Google Fonts y puede usar fuentes de respaldo si no hay conexión.

## Estructura del proyecto

```text
quizzy/
├── .gitignore
├── README.md
├── app.js
├── index.html
└── styles.css
```

`index.html` está en la raíz y enlaza `styles.css` y `app.js` con rutas relativas, compatibles con GitHub Pages.

## Ejecución local

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Brisgregorio/quizzy.git
   ```

2. Abre `quizzy/index.html` en un navegador moderno.
3. Crea una cuenta o inicia sesión y comienza la aventura.

La contraseña solo puede registrarse si el navegador dispone de Web Crypto API. GitHub Pages, servido mediante HTTPS, proporciona un contexto seguro para esa API.

## Publicación

GitHub Pages se publica mediante **Deploy from a branch**, rama `main`, carpeta `/(root)`. El archivo de entrada es `index.html`, ubicado en la raíz.

## Repositorio

[Brisgregorio/quizzy en GitHub](https://github.com/Brisgregorio/quizzy)

## Autoría y licencia

No se especifica autoría institucional ni licencia en este repositorio.
