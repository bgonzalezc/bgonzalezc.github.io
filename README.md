# Portafolio · Benjamín González

Portafolio personal de **Benjamín González (VISAQ)**, estudiante de Ingeniería Civil Informática en la Universidad San Sebastián. Muestra mis proyectos, habilidades, logros, experiencia y formación en desarrollo de software, análisis de datos, automatización e infraestructura.

🔗 **Sitio:** https://bgonzalezc.github.io

![Vista previa del portafolio](og-image.png)

## Características

- **Bilingüe (ES / EN):** botón en el menú para cambiar de idioma. La elección se guarda en el navegador, y la primera visita usa el idioma del navegador.
- **Memorias de proyectos:** cada proyecto es una tarjeta SD. Se arrastra (o se toca) hasta un computador retro, que la "lee" y muestra en su pantalla la descripción, la contribución, las tecnologías y los enlaces. En celular basta con tocarla, o mantenerla presionada para arrastrarla. Funciona con teclado (Enter para insertar, Esc para expulsar).
- **En acción:** galería con capturas reales de los repositorios (`assets/shots/`), que se amplían al tocarlas.
- **Ahora mismo:** franja con la disponibilidad para práctica, lo que estoy haciendo y cifras animadas.
- **Logros y metas con Daruma:** cada meta es un Daruma ilustrado en SVG. Un ojo pintado indica que la meta está en progreso y los dos ojos, que está cumplida.
- **Diseño adaptable:** menú a pantalla completa en celular; el computador y las memorias se apilan en pantallas pequeñas.
- **Accesibilidad:** navegación por teclado, enlace para saltar al contenido, textos alternativos y respeto por la opción de *reducir movimiento* del sistema.
- **Rendimiento:** un solo archivo HTML sin dependencias ni proceso de compilación.
- **SEO:** metadatos Open Graph y Twitter, imagen para compartir en redes, datos estructurados (schema.org), `sitemap.xml` y `robots.txt`.

## CV

El CV está en `cv/`, con el mismo diseño del portafolio:

- `cv/index.html`: plantilla editable. Ábrela en el navegador; con `?lang=en` se ve la versión en inglés.
- `cv/CV_Benjamin_Gonzalez_ES.pdf` y `cv/CV_Benjamin_Gonzalez_EN.pdf`: los PDF que se descargan desde el botón "Descargar CV".

Para regenerar los PDF después de editar la plantilla, abre `cv/index.html` en Chrome y usa **Imprimir → Guardar como PDF** (tamaño A4, márgenes "Ninguno" y "Gráficos de fondo" activado).

## Formulario de contacto

El formulario envía los mensajes a tu correo con [FormSubmit](https://formsubmit.co), sin crear cuenta. La primera vez que alguien lo use, FormSubmit te manda un correo de activación a la dirección de `CFG.email`; confírmalo **una sola vez**. Si el envío falla, el formulario abre la aplicación de correo del visitante como respaldo.

## Estadísticas de visitas

El sitio usa [GoatCounter](https://www.goatcounter.com), que es gratis, no usa cookies y respeta la privacidad. Para activarlo:

1. Crea una cuenta en goatcounter.com y elige un código, por ejemplo `visaq`, para que tu panel sea `visaq.goatcounter.com`.
2. Pon ese código en `CFG.goatcounter` dentro de `index.html`.

Además de las visitas, se cuentan las descargas del CV (`descarga-cv-es` y `descarga-cv-en`).

## Tecnologías

HTML, CSS y JavaScript sin frameworks · SVG · Google Fonts · GitHub Pages

## Cómo editar el contenido

Todo el contenido está en el `<script>` de `index.html`:

| Qué cambiar | Dónde |
| --- | --- |
| Correo, GitHub y LinkedIn | `CFG` |
| Textos fijos de la página (ES / EN) | `T` |
| Proyectos (memorias SD) | `D` |
| Capturas de "En acción" | `SHOTS` (imágenes en `assets/shots/`; `b` = proyecto al que pertenece) |
| Disponibilidad y "Ahora mismo" | `NOW` |
| Habilidades | `SK` (traducciones en `TT`) |
| Experiencia y certificaciones | `EXP` y `CERTS` |
| Logros y metas (Daruma) | `GOALS` |

Cada texto se puede escribir como `{es:'…', en:'…'}` para que tenga versión en ambos idiomas.

En `GOALS`:

- `status`: `pending` (sin ojos), `in-progress` (un ojo) o `completed` (dos ojos)
- `color`: `red`, `blue`, `gold`, `green`, `purple` o `black`
- `eyeStyle`: `ink`, `gold` o `vermilion`
- `kanji`: el carácter que aparece en el vientre del Daruma
- Fechas opcionales: `startDate`, `targetDate` y `completionDate`, en formato `YYYY`, `YYYY-MM` o `YYYY-MM-DD`

## Ver en local

```bash
git clone https://github.com/bgonzalezc/bgonzalezc.github.io.git
cd bgonzalezc.github.io
python3 -m http.server 8000   # luego abre http://localhost:8000
```

## Contacto

- GitHub: [@bgonzalezc](https://github.com/bgonzalezc)
- LinkedIn: [Benjamín González Carrasco](https://www.linkedin.com/in/benjam%C3%ADn-gonz%C3%A1lez-carrasco-08227832a/)
