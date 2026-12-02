# Juego de Adivinar el Sonido (Experiencia Educativa Interactiva)
**Asignatura:** Taller de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Estudiante:** Martín Donoso  
**Profesor:** Jorge Forero  
**Aplicación Web:** [Ver Juego Desplegado](https://martindonoso2005-cell.github.io/Juego-Adivinar-Sonido/)  

---

## Objetivos
- Usar el **sonido como interfaz activa**: el audio es la información con la que se toma cada decisión, no un acompañamiento.
- Diseñar un juego educativo de **entrenamiento auditivo** para reconocer sonidos de animales.
- Dar retroalimentación inmediata ante cada acierto o error y mostrar el puntaje final.

## Público y contexto de uso
Niños en edad preescolar y de primeros años de básica, solos o acompañados por un adulto o educador, en un computador o tablet en la casa o en la sala de clases. Las imágenes grandes y los botones simples permiten jugar sin saber leer bien.

---

## 1. Concepto Pedagógico y Mecánica de Interacción
La aplicación consiste en una experiencia educativa e interactiva diseñada para el entrenamiento auditivo y la asociación de estímulos acústicos. A diferencia de interfaces con sonido pasivo o música de fondo, en este juego el audio actúa como interfaz activa principal de toma de decisiones.

* **Tema:** Reconocimiento y discriminación auditiva de animales.
* **Mecánica Lúdica:** El sistema reproduce un estímulo sonoro aleatorio y el usuario debe identificar a qué animal corresponde entre las opciones presentadas.
* **Feedback:** Proporciona retroalimentación inmediata (sonora/visual) ante aciertos y errores.

---

## 2. Banco de Sonidos y Edición de Audio
El proyecto integra 8 registros de audio de animales recortados y procesados individualmente para su interacción web:

| Archivo | Elemento Representado | Formato |
| :--- | :--- | :--- |
| `cerdo.wav` | Cerdo | WAV Audio |
| `gallina.wav` | Gallina | WAV Audio |
| `gato.wav` | Gato | WAV Audio |
| `leon.wav` | León | WAV Audio |
| `oveja.wav` | Oveja | WAV Audio |
| `perro.wav` | Perro | WAV Audio |
| `pollito.wav` | Pollito | WAV Audio |
| `vaca.wav` | Vaca | WAV Audio |

* **Tratamiento Técnico:** Recortes de transientes, normalización de volumen y limpieza para garantizar que los audios se reproduzcan de forma clara y sin latencia al activarse por la interacción del usuario.

---

## 3. Diagrama de Flujo del Juego

```text
[ INICIO ]
    │
    ▼
[ Carga de la aplicación web (index.html) ]
    │
    ▼
[ Sistema selecciona y reproduce un estímulo sonoro (.wav) ]
    │
    ▼
[ Usuario escucha y selecciona una opción ]
    │
    ├─► ¿Opción Correcta?
    │       ├── SÍ ──► Feedback de acierto
    │       └── NO ──► Feedback de error
    │
    ▼
[ Sistema pasa al siguiente estímulo sonoro ]
```

---

## Proceso
1. **Banco de sonidos:** se eligieron 8 animales reconocibles y se recortaron y normalizaron sus audios (sección 2).
2. **Dos modos:** primero **Explorar** (se ve el animal y se escucha su sonido, para aprender) y después **Adivinar** (se escucha el sonido y hay que elegir el animal), para que el niño no llegue a la prueba sin haber escuchado los sonidos.
3. **Flujo del juego:** se definió en el diagrama de la sección 3 y se implementó en `index.html`.
4. **Ajustes de publicación:** se corrigió el nombre del archivo principal (`index.html.html`), que impedía abrir la página en GitHub Pages, y se ajustó la página con el estilo retro común del portafolio.

![Modo Explorar del juego](docs/interfaz.jpg)

## Tecnologías
- **HTML, CSS y JavaScript** sin librerías externas.
- Elemento de **audio HTML5** para reproducir los sonidos.
- Tipografía *Press Start 2P* (Google Fonts) y publicación con **GitHub Pages**.

## Cómo usarlo
1. Abre el [juego publicado](https://martindonoso2005-cell.github.io/Juego-Adivinar-Sonido/).
2. En **Explorar**, toca la imagen o **Sonar** para escuchar a cada animal, y usa **Atrás** / **Sig.** para recorrerlos.
3. En **Adivinar**, escucha el sonido y elige el animal correcto. Al final aparece el puntaje.

En local, descarga el repositorio y abre `index.html` (o usa `python -m http.server 8000` si el navegador bloquea los audios).

## Estructura del repositorio
```text
├── index.html   # Juego completo (estructura, estilos y lógica)
├── *.wav        # 8 sonidos de animales
├── docs/        # Captura de la interfaz
└── README.md
```
