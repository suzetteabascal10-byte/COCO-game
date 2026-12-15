# 🐊 CocoFracción 3D: El Pantano Numérico

Videojuego educativo en 3D para **practicar fracciones** jugando. El jugador elige un personaje, responde preguntas de fracciones y avanza, pelea o anota goles según sus respuestas.

🎮 **Juégalo en línea:** https://coco-game.amplify.app/

---

## 📖 Descripción

CocoFracción 3D convierte la práctica de fracciones en una aventura en un pantano. Las respuestas correctas dan puntos, racha y ventaja en el juego: en la batalla solo atacas si respondes bien, y en los penales tanto el tirador como el arquero deben contestar.

El juego completo está en **un solo archivo HTML** (`index.html`), sin instalación.

## ✨ Características

- 10 personajes en 3D, cada uno con su propio baile de victoria.
- 8 niveles de evolución, con disfraz 3D distinto en cada uno.
- 4 modos de juego.
- 5 arenas de combate, dos de ellas con gradas y público 3D.
- 3 dificultades matemáticas: Tranquilo, Aventura y Experto.
- Vidas, temporizador, puntos y racha de aciertos.
- 3 ayudas: pista, +8 segundos y quitar una opción.
- Barras visuales de fracciones para entender cada pregunta.
- Pausa, sonido activable y Salón de la Fama con récords.

## 🕹️ Modos de juego

| Modo | Jugadores | Descripción |
|---|---|---|
| 🦖 **Aventura** | 1 | Recorres 8 niveles y evolucionas hasta Gladiador Supremo. |
| 👥 **Duelo Pantano** | 2 (por turnos) | Con 3 errores quedas eliminado. |
| ⚔️ **Batalla Rojo Fuego** | 2 (1 contra 1) | Cada jugador tiene 100 PS y 4 ataques de 22 a 42 PS que solo funcionan si respondes bien. |
| ⚽ **Penales 3D** | 2 equipos | Gana el primero en llegar a 5 goles. El tirador y el arquero responden. |

## 📈 Niveles de evolución

| Nivel | Rango | Tema de fracciones |
|---|---|---|
| 1 | Cría del Arroyo | Identificar fracciones visualmente |
| 2 | Explorador del Río | Suma y resta con igual denominador |
| 3 | Guardián del Manglar | Comparar fracciones multiplicando en cruz |
| 4 | Rey del Pantano | Multiplicación de fracciones |
| 5 | Cyber Gamer | Simplificar y multiplicar rápido |
| 6 | Trooper Táctico | Precisión numérica |
| 7 | Agente Smoking | Equivalencias |
| 8 | Gladiador Supremo | Todas las operaciones |

## 🐸 Personajes

| Personaje | Baile de victoria |
|---|---|
| 🐊 Coco | Take the L |
| 🐊 Kaimán | Electro Shuffle |
| 🐍 Sibilina | Snake Wave |
| 💜 Violeta | Star Power |
| 🐸 Saltarín | Floss |
| 👑 Don Sapo | Orange Justice |
| 🦖 Rex | Dab Épico |
| 🐢 Shelly | Breakdance Spin |
| 🦝 Bandido | Moonwalk |
| 😈 Drako (villano) | Guitarra Eléctrica |

**Equipos de los penales:** Legión de Cocodrilos, Depredadores del Fango, Pantano FC y Swamp Warriors.

## 🛠️ Tecnologías

- **HTML, CSS y JavaScript**
- **AWS** (arquitectura serverless):
  - **AWS Amplify**: hosting web y CI/CD
  - **API Gateway**: API REST HTTPS (`/scores`)
  - **AWS Lambda**: valida el puntaje y la evolución
  - **DynamoDB**: tabla NoSQL de récords

> El guardado de récords en la nube es opcional. El juego tiene un panel para escribir la URL de la API de AWS; sin ella, el juego funciona igual.

## ▶️ Cómo ejecutarlo

**Opción 1: en línea**
Abre https://coco-game.amplify.app/

**Opción 2: en tu computadora**
1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` con tu navegador (Chrome, Edge o Firefox).
3. Necesitas conexión a internet, porque el juego carga Tailwind, Three.js, Tone.js y las fuentes desde la web.

## 📁 Estructura del repositorio

```
├── index.html   # El juego completo
└── README.md    # Este archivo
```

## 👤 Suzette Sarahi Abascal Rojas - Jhonatan Isac Espinosa Lule

**Jhonatan Isac Espinosa Lule**
Instituto Politécnico Nacional (IPN), ESIME Culhuacán
Proyecto de la materia Fundamentos de Programación
