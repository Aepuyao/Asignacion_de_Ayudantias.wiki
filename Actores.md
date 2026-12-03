| Actor | Participación |
|---|---|
| Profesor | Define los bloques horarios y asigna ayudantes a los paralelos. |
| Ayudante | Indica su disponibilidad al profesor y coordina horarios con los alumnos. |
| Estudiante | Registra sus horarios disponibles para la ayudantía. |

## Interacciones

```mermaid
flowchart LR
  P[Profesor] --> A1([Definir bloques horarios])
  P --> A2([Asignar ayudantes a paralelos])
  Y[Ayudante] --> A3([Indicar disponibilidad al profesor])
  Y --> A4([Coordinar horario con alumnos])
  E[Estudiante] --> A5([Marcar horarios disponibles])
  A3 -.-> A2
  A5 -.-> A4
```
