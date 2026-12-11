<div align="center">

# 🐍 Snake Game · Python + Turtle

El clásico juego de la serpiente, construido con **Programación Orientada a Objetos**.

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)

**Autora:** María José Clavijo Rodríguez

</div>

---

## 📖 Descripción

Juego arcade en el que controlas una serpiente que crece al comer y pierde si choca con
las paredes o con su propio cuerpo. El proyecto está dividido en clases independientes
(serpiente, comida, marcador y lógica principal) para practicar diseño orientado a objetos.

---

## ✨ Características

- Movimiento continuo con control por teclado.
- Crecimiento de la serpiente al comer.
- Detección de colisiones con paredes y con el propio cuerpo.
- Puntuación en pantalla y **récord de la sesión**.
- Reinicio automático de la partida.

---

## 🎮 Controles

| Tecla | Acción |
| :--- | :--- |
| ↑ | Mover hacia arriba |
| ↓ | Mover hacia abajo |
| ← | Mover a la izquierda |
| → | Mover a la derecha |

---

## 🚀 Ejecución

```bash
python -m pip install -r requirements.txt
python main.py
```

> Requiere Python 3.9+ con soporte para `turtle` (incluido en la instalación estándar).

---

## 🗂️ Estructura

```
.
├── main.py          # Bucle del juego y eventos
├── snake.py         # Clase Snake (movimiento y crecimiento)
├── food.py          # Clase Food (posición aleatoria)
├── scoreboard.py    # Clase Scoreboard (puntuación y récord)
└── requirements.txt
```

---

## 🎓 Conceptos aplicados

- Programación Orientada a Objetos (herencia de `Turtle`).
- Manejo de eventos por teclado.
- Detección de colisiones.
- Control del estado del juego y sistema de puntuación.

---

## 👩‍💻 Autora

**María José Clavijo Rodríguez**

- 🐙 GitHub: [@MariaJ2004](https://github.com/MariaJ2004)
- 🌐 Portafolio: [mariaj2004.github.io](https://mariaj2004.github.io)
- 💼 LinkedIn: [María José Clavijo Rodríguez](https://www.linkedin.com/in/maria-jos%C3%A9-clavijo-rodriguez)
