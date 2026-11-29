<div align="center">

<img src="assets/cover.png" alt="ScrumQuest: Taro y su equipo en la oficina" width="560">

# ScrumQuest

### Aprende Scrum jugando

Eres **Taro**, un pasante que llega a un equipo de desarrollo de verdad.
Decides, ves las consecuencias y entiendes por qué Scrum funciona.

[![Jugar en el navegador](https://img.shields.io/badge/%E2%96%B6%20Jugar%20ahora-F5C542?style=for-the-badge&labelColor=1E1B2E)](https://franciamarin911.github.io/scrumquest-web/)
[![Ver en itch.io](https://img.shields.io/badge/itch.io-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://franciamarin911.itch.io/scrumquest)

![Unity 6](https://img.shields.io/badge/Unity-6-222C37?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white)
![Pixel art](https://img.shields.io/badge/arte-pixel%20art-A78BDA)
![Idioma](https://img.shields.io/badge/idioma-espa%C3%B1ol-5B4B8A)
![UNIVALLE](https://img.shields.io/badge/UNIVALLE-La%20Paz%2C%20Bolivia-1E1B2E)

</div>

---

## ✨ ¿De qué trata?

**ScrumQuest** es un videojuego educativo en pixel art. Eres un pasante nuevo en un equipo que desarrolla un videojuego llamado **«El Reino de los Secretos»**. Durante **cinco Sprints** trabajas con la Product Owner, el Scrum Master, los Developers y el cliente. Cada conversación te obliga a decidir, y cada decisión mueve cuatro medidores:

| Medidor | Qué representa |
|---|---|
| ⭐ **Valor** | Cuánto aprovecha el cliente lo que se construye |
| 🛡️ **Calidad** | Qué tan bien probado y terminado está el producto |
| 💗 **Ánimo** | Cómo se siente el equipo |
| 🕐 **Tiempo** | Las horas que quedan en el Sprint |

No hay respuestas obvias: tras cada decisión, **Scrumy**, el robot guía, te explica por qué funcionó o por qué no. Al terminar, el final del proyecto depende de lo que hiciste.

## 🎮 Juega

| Dónde | Enlace |
|---|---|
| 🌐 Navegador (GitHub Pages) | https://franciamarin911.github.io/scrumquest-web/ |
| 🕹️ itch.io | https://franciamarin911.itch.io/scrumquest |

> Se juega **con teclado** y funciona mejor en Chrome, Edge o Firefox, desde una computadora. Una partida completa dura entre 40 y 60 minutos.

## 🔁 Cómo fluye cada Sprint

```mermaid
flowchart LR
  A[Prólogo con Scrumy] --> B[Sprint Planning]
  B --> C[Daily Scrum]
  C --> D[Trabajo en tu escritorio]
  D --> E[Sprint Review con Nina]
  E --> F[Retrospectiva]
  F -->|siguiente Sprint| B
  F -->|Sprint 5| G[Final del proyecto]
```

## 🗓️ Los cinco Sprints

| Sprint | Historia | Lo que aprendes | Se desbloquean en la arcade |
|:---:|---|---|---|
| **1** | Tu primer día | Product Backlog, Objetivo del Sprint, Definición de Terminado, Daily | Caza-bugs · Ordena el Backlog |
| **2** | Refinar y estimar | Historias de usuario, criterios de aceptación, Planning Poker | Código al vuelo · Planning Poker |
| **3** | Imprevistos | Impedimentos, conflictos en el equipo, cambios de requisito | Pipeline · ¿Impedimento o no? |
| **4** | Calidad primero | Deuda técnica, integración, Definición de Terminado | Esquiva los errores · Arma la DoD |
| **5** | Entrega final | Priorizar por valor, entrega, retrospectiva final | Despliegue final · Retro de post-its |

## 👥 El equipo del juego

| Personaje | Rol Scrum | Qué hace |
|---|---|---|
| **Taro** | Pasante (tú) | Toma las decisiones |
| **Scrumy** | Robot guía | Te orienta y explica |
| **Sofía** | Product Owner | Decide qué se construye y en qué orden |
| **Mateo** | Scrum Master | Facilita Scrum y quita obstáculos |
| **Leo** | Developer | Programa, prueba y termina las tareas |
| **Nina** | Cliente | Pide el producto y opina en la Review |
| Ana, Dani e Iván | Developers | Se suman en los Sprints siguientes |

## 🧩 Lo que encuentras en la oficina

- 💬 **Conversaciones ramificadas** con varias versiones de cada pregunta, para que dos partidas nunca sean idénticas.
- 🕹️ **Diez minijuegos** que se desbloquean con cada Sprint y se pueden rejugar en la arcade.
- 📚 **Glosario de Scrum** en los libreros: 42 términos explicados con palabras sencillas.
- 🖥️ **Estación de trabajo** donde eliges cómo trabajar cada tarea y enfrentas imprevistos.
- 📋 **Tablero del Sprint**, reportes imprimibles y una Retrospectiva al final de cada semana.
- ⏱️ **Reloj de la jornada** en tiempo real, con avisos de Mateo cada día.
- 🧑‍🤝‑🧑 **Un equipo con vida propia**: se sientan a teclear, conversan, corren a la Daily y reaccionan a lo que respondes.

## ⌨️ Controles

| Tecla | Acción |
|---|---|
| `W` `A` `S` `D` o flechas | Caminar |
| `Shift` | Correr |
| `E` | Interactuar o sentarte |
| `Q` | Hablar con Scrumy |
| `Tab` | Tablero del Sprint |
| `1` – `4` | Elegir una respuesta |
| `Espacio` o clic | Saltar el texto |
| `P` o `Esc` | Menú y pausa |
| `+` `-` | Volumen |
| `M` | Silenciar |

## 🛠️ Tecnología

- **Motor:** Unity 6 (URP 2D)
- **Lenguaje:** C#
- **Entrada:** Input System
- **Interfaz:** TextMeshPro (fuentes VT323 y Press Start 2P)
- **Arte:** pixel art de 32 píxeles por unidad
- **Audio:** sonidos y música generados por código
- **Publicación:** WebGL en GitHub Pages e itch.io

## 📁 Contenido de este repositorio

```
scrumquest-web/
├── index.html        Página de presentación
├── play/             Versión jugable (compilación WebGL de Unity)
├── assets/           Portada y capturas
└── README.md
```

> Este repositorio contiene solo la **versión compilada**. El código fuente del proyecto se mantiene en un repositorio aparte.

## 🎓 Créditos

Proyecto universitario desarrollado por:

- **Francia Andrea Marin Moron**
- **Hugo Camilo Cussi Suxo**
- **Felipe Uriel Estevez Martinez**

**Docente:** Marco Antonio Avendaño Ajata

**Universidad:** Universidad Privada del Valle (**UNIVALLE**), La Paz, Bolivia

---

<div align="center">

Hecho con cariño y mucho café ☕ en La Paz, Bolivia · 2026

</div>
