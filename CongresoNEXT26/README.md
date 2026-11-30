# Mi NEXT 2026

<p align="center">
  <img src="./assets/next-utxj.png" alt="Segundo Congreso Internacional NEXT UTXJ 2026" width="280">
</p>

Bitácora digital de **Angel de Jesus Baños Tellez**, matrícula **230592**, estudiante de Ingeniería en Gestión y Desarrollo de Software. Documenta un recorrido por 24 actividades del Congreso Internacional NEXT UTXJ, celebrado del 23 al 27 de noviembre de 2026.

**[Abrir la experiencia en GitHub Pages](https://angeljdev.github.io/10A-IDGS_INTEGRADORA_230592/CongresoNEXT26/)**

## Objetivo

Organizar las actividades del congreso y relacionar sus temas con aprendizajes, aplicaciones en proyectos y reflexiones personales. La presentación utiliza un recorrido horizontal inspirado en el formato de resúmenes interactivos como Apple Replay, con pantallas por actividad, fotografías de ponentes y transiciones animadas.

## Contenido del recorrido

| Día | Fecha | Actividades | Temas del itinerario |
| --- | --- | --- | --- |
| Lunes | 23 de noviembre de 2026 | 7 | Lenguaje natural, IA responsable, agentes, seguridad, robótica y análisis de datos |
| Martes | 24 de noviembre de 2026 | 2 | Motivación y resolución de errores en sistemas |
| Miércoles | 25 de noviembre de 2026 | 6 | IA, seguridad informática y aplicaciones en salud |
| Jueves | 26 de noviembre de 2026 | 2 | Modelos de Machine Learning con Scikit-Learn |
| Viernes | 27 de noviembre de 2026 | 7 | Formación, IA, desarrollo de software y ecosistemas digitales |

Cada actividad presenta su título, horario, ponente, ubicación y notas organizadas en seis apartados.

- **Lo que aprendí** recoge las ideas centrales del tema.
- **Cómo lo aplicaría** conecta el tema con proyectos y formación profesional.
- **Mi reflexión** registra una valoración personal y posibles preguntas.
- **Conclusiones** sintetiza la idea que deja el tema.
- **Mi interés** identifica el aspecto que deseo explorar.
- **Reto personal** propone una acción concreta para ponerlo en práctica.

El cierre del recorrido incluye un compromiso personal editable.

## Funcionalidades

- Navegación horizontal mediante flechas, teclado y gestos táctiles.
- Acceso directo por día y directorio de las 24 actividades.
- Barra de progreso con acceso a cada pantalla.
- Reproducción automática con intervalos de diez segundos y control de pausa.
- Fondo animado, partículas de luz, entradas escalonadas y movimiento suave en las fotografías.
- Animaciones que respetan la preferencia de movimiento reducido.
- Fotografías de ponentes en marcos grandes del mismo tamaño dentro de cada diseño adaptable.
- Notas y compromiso editables con guardado en el navegador.
- Descarga de notas en Markdown.
- Impresión de la bitácora y exportación a PDF desde el navegador.

## Fotografías e identidad gráfica

El logotipo del Congreso NEXT UTXJ se encuentra en `assets/next-utxj.png`. Las imágenes de 22 actividades proceden de los recursos publicados en el boleto del congreso y se cargan desde sus direcciones de Cloudinary.

Los dos talleres de Scikit-Learn carecen de fotografía en el boleto consultado y muestran una tarjeta con sus ponentes. Las imágenes se amplían para llenar un marco uniforme mediante `object-fit: cover`, con el encuadre orientado hacia la zona superior. Según las proporciones de cada original, puede recortarse parte de la imagen. La nitidez depende de la resolución del recurso original.

El uso de los logotipos y fotografías corresponde a una evidencia académica del evento. Sus derechos pertenecen a sus respectivos titulares.

## Uso de la bitácora

1. Abre el sitio y pulsa **Comenzar mi recorrido**.
2. Avanza con las flechas de la interfaz, las teclas izquierda y derecha o un gesto horizontal en pantalla táctil.
3. Selecciona un día o abre **Ver las 24 actividades** para saltar a un tema.
4. Pulsa **Mis notas y aprendizajes** para consultar y editar los textos de la actividad.
5. En la pantalla final, utiliza **Editar mi compromiso**.
6. Descarga una copia con **Descargar notas** o utiliza **Imprimir / PDF**.

## Notas y asistencias

Las notas iniciales son textos de apoyo redactados a partir de los títulos y temas de las actividades. Son editables para ajustarlos a la experiencia del titular.

La asistencia personal se registra como una declaración del titular dentro de la bitácora. El detalle de cada actividad también conserva el estado observado en el portal al preparar el sitio. Ese estado es una captura de información y puede diferir de cambios posteriores en el sistema del congreso.

## Persistencia y privacidad

Las ediciones se guardan mediante `localStorage` con la clave `next2026-230592-v2`. Se conservan en el navegador y origen donde se realizan, y pueden perderse al borrar los datos del sitio o al utilizar navegación privada. La descarga en Markdown permite conservar una copia.

El sitio presenta el nombre, la matrícula y el itinerario autorizados por el titular. Las ediciones de notas se realizan localmente en el navegador. El enlace privado del boleto y su token de acceso se excluyen del código publicado.

Las fotografías y las tipografías requieren conexión a sus proveedores externos. El sitio requiere conexión para cargar sus recursos.

## Implementación

| Recurso | Uso |
| --- | --- |
| HTML5 | Estructura de pantallas, controles y diálogos |
| CSS3 | Diseño adaptable, marcos de imágenes, gradientes y animaciones |
| JavaScript | Navegación, estado de la bitácora, reproducción y exportación |
| localStorage | Persistencia de las ediciones |
| GitHub Pages | Publicación del sitio estático |
| Google Fonts | Familias DM Sans y Archivo Black |
| Cloudinary | Imágenes publicadas en el boleto del evento |

El proyecto funciona como un sitio estático. El documento `index.html` contiene la estructura, estilos, datos de actividades y lógica de interacción.

## Archivos del repositorio

| Archivo | Contenido |
| --- | --- |
| `index.html` | Experiencia interactiva y bitácora |
| `assets/next-utxj.png` | Logotipo del Congreso NEXT UTXJ |
| `README.md` | Documentación del proyecto y guía de uso |

## Ejecución local

Descarga o clona el repositorio y abre `index.html` en un navegador. Para utilizar un origen HTTP local estable, puedes servir la carpeta con una herramienta de servidor estático disponible en tu equipo.

Las ediciones realizadas en un origen local se guardan de forma independiente a las realizadas en GitHub Pages.

## Publicación

GitHub Pages publica la rama `main` desde la raíz del repositorio. Esta experiencia se encuentra en la carpeta `CongresoNEXT26/` y las actualizaciones de `CongresoNEXT26/index.html` se despliegan mediante el flujo de Pages configurado.

## Autor

**Angel de Jesus Baños Tellez**  
Matrícula **230592**  
Ingeniería en Gestión y Desarrollo de Software  
Universidad Tecnológica de Xicotepec de Juárez

Documentación preparada el 30 de noviembre de 2026.
