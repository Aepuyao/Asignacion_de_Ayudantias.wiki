Cómo el sistema decide qué ayudante queda en cada horario de ayudantía. El código está en [`src/lib/asignacion/algoritmo.ts`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/src/lib/asignacion/algoritmo.ts).

## Qué resuelve

Dados los horarios de una asignación (cada uno con `cant_ayudantes` cupos) y las selecciones de los participantes (los horarios que marcaron y su máximo `cant_ayudantias`), el algoritmo entrega una asignación que, en este orden de prioridad:

1. **Cubre la mayor cantidad posible de cupos.**
2. **Reparte la carga de forma equilibrada:** solo entrega un segundo horario a alguien cuando no hay otra forma de cubrir ese cupo.

Siempre respeta estas reglas:

- Nadie recibe un horario que no marcó.
- Ningún horario recibe más ayudantes que sus cupos.
- Nadie recibe más horarios que su máximo.
- Nadie recibe dos horarios que se solapen.

## La idea: una red de flujo

El problema se modela como una red por la que "fluyen" asignaciones desde un origen hasta un destino. Cada unidad de flujo que llega al destino es un ayudante asignado a un horario.

![Red de flujo del algoritmo con un ejemplo](images/red-de-flujo.svg)

| Arista | Capacidad | Costo | Para qué sirve |
|---|---|---|---|
| Origen → selección | 1 por cada horario que la persona puede recibir | 1 el primero, 2 el segundo, 3 el tercero… | Limita el máximo por persona y penaliza la carga extra |
| Selección → grupo de choque | 1 | 0 | Un solo horario por grupo de horarios que se solapan |
| Grupo → horario | 1 | 0 | Solo existe si la persona marcó ese horario |
| Horario → destino | `cant_ayudantes` | 0 | Limita los cupos del horario |

En el ejemplo del diagrama, Ana puede recibir 2 horarios y marcó los tres; Beto puede recibir 1 y solo marcó jueves P1. Jueves P1 y P2 están en el mismo bloque, así que Ana no puede quedar en ambos. La solución cubre los 3 cupos: Ana queda en lunes y jueves P2, y Beto en jueves P1.

## Por qué cubre el máximo de cupos

El algoritmo calcula un **flujo máximo**: sigue agregando asignaciones mientras exista algún camino del origen al destino con capacidad libre. Ese camino puede **reacomodar** asignaciones anteriores (recorriendo aristas "hacia atrás"), por eso no cae en la trampa de una elección codiciosa.

Ejemplo: Ana marcó lunes y martes; Beto solo lunes. Si Ana se queda con lunes, Beto queda sin horario. El flujo máximo mueve a Ana a martes y deja lunes para Beto: 2 cupos cubiertos en vez de 1.

## Por qué reparte la carga

Entre todas las soluciones que cubren el máximo de cupos, el algoritmo elige la de **menor costo total**. Como el k-ésimo horario de una persona cuesta k, concentrar la carga es caro.

Ejemplo: 4 horarios, Ana y Beto marcaron todos y pueden recibir hasta 4.

| Reparto | Costo |
|---|---|
| Ana 4, Beto 0 | 1 + 2 + 3 + 4 = 10 |
| Ana 3, Beto 1 | (1 + 2 + 3) + 1 = 7 |
| **Ana 2, Beto 2** | (1 + 2) + (1 + 2) = **6** |

El costo nunca reduce la cobertura: el algoritmo primero maximiza el flujo y el costo solo decide entre soluciones con la misma cobertura.

## Choques de horario

Antes de armar la red, los horarios de cada día se agrupan: dos horarios quedan en el mismo **grupo de choque** si sus intervalos se cruzan, aunque sea parcialmente. Cada persona tiene un nodo por grupo con capacidad 1, así que recibe a lo sumo un horario de cada grupo.

- Mismo bloque (por ejemplo, jueves 14:00 de los paralelos 1 y 2): chocan.
- 9:00 a 10:30 y 10:00 a 11:00: chocan.
- 9:00 a 10:30 y 10:30 a 12:00: **no** chocan (son consecutivos).
- El mismo bloque en días distintos: no chocan.

**Limitación:** el agrupamiento es encadenado. Si A choca con B y B con C, los tres quedan en un grupo aunque A y C no choquen. Nunca produce un choque, pero en ese caso raro puede dejar un cupo sin cubrir. Solo ocurre en planillas personalizadas con bloques solapados; en una planilla normal los bloques no se cruzan.

## Cómo se calcula

Se usa el método de **caminos más cortos sucesivos**: en cada paso se busca el camino más barato del origen al destino en la red residual (con Bellman-Ford, porque las aristas hacia atrás tienen costo negativo) y se envía flujo por él. Termina cuando no queda camino. Con 120 horarios y 400 ayudantes tarda menos de medio segundo.

El resultado es determinista: la misma entrada siempre produce la misma asignación.

## Uso

```ts
import { asignar } from "@/lib/asignacion/algoritmo";

const resultado = asignar(
  [
    { id: "h1", dia: 1, horaInicio: "08:15", horaTermino: "09:25", cantAyudantes: 1 },
    { id: "h2", dia: 4, horaInicio: "14:00", horaTermino: "15:10", cantAyudantes: 2 },
  ],
  [
    { id: "s1", cantAyudantias: 2, horarios: ["h1", "h2"] },
    { id: "s2", cantAyudantias: 1, horarios: ["h2"] },
  ],
);
// resultado.asignaciones → [{ idSeleccion, idHorario }, …]  (filas para la tabla resultado)
// resultado.cuposCubiertos, resultado.cuposTotales
// resultado.sinCubrir    → [{ idHorario, faltan }]
```

Los nombres siguen el [[Modelo de Datos|Modelo-de-Datos]]: `horario.cant_ayudantes`, `seleccion.cant_ayudantias` y `seleccion_horario` como lista de horarios marcados. Las horas se aceptan con o sin segundos, como las entrega Postgres. Los horarios desconocidos o repetidos en una selección se ignoran; los ids repetidos y las horas inválidas producen un error.

## Pruebas

En [`src/lib/asignacion/algoritmo.test.ts`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/src/lib/asignacion/algoritmo.test.ts), con Vitest (`npm test`):

- Casos sin solución completa, que requieren más de un horario por ayudante y sin disponibilidad.
- Choques por mismo bloque, por solapamiento parcial y horarios consecutivos.
- La trampa de la elección codiciosa.
- **300 casos pequeños al azar** comparados con una búsqueda exhaustiva de todas las combinaciones: el algoritmo logra la misma cobertura y el mismo equilibrio que el óptimo.
- Un volumen mayor al esperado: 120 horarios y 400 ayudantes.
