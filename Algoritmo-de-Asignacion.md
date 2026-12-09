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

| Arista | Capacidad | Para qué sirve |
|---|---|---|
| Origen → selección | 1 por cada horario que la persona puede recibir; la primera es de nivel 1, la segunda de nivel 2… | Limita el máximo por persona; los niveles reparten la carga |
| Selección → grupo de choque | 1 | Un solo horario por grupo de horarios que se solapan |
| Grupo → horario | 1 | Solo existe si la persona marcó ese horario |
| Horario → destino | `cant_ayudantes` | Limita los cupos del horario |

En el ejemplo del diagrama, Ana puede recibir 2 horarios y marcó los tres; Beto puede recibir 1 y solo marcó jueves P1. Jueves P1 y P2 están en el mismo bloque, así que Ana no puede quedar en ambos. La solución cubre los 3 cupos: Ana queda en lunes y jueves P2, y Beto en jueves P1.

## Por qué cubre el máximo de cupos

El algoritmo calcula un **flujo máximo**: sigue agregando asignaciones mientras exista algún camino del origen al destino con capacidad libre. Ese camino puede **reacomodar** asignaciones anteriores (recorriendo aristas "hacia atrás"), por eso no cae en la trampa de una elección codiciosa.

Ejemplo: Ana marcó lunes y martes; Beto solo lunes. Si Ana se queda con lunes, Beto queda sin horario. El flujo máximo mueve a Ana a martes y deja lunes para Beto: 2 cupos cubiertos en vez de 1.

## Por qué reparte la carga

El flujo se calcula **por niveles**:

1. Solo se abren las aristas de nivel 1 (a lo más un horario por persona) y se calcula el flujo máximo.
2. Se abren las de nivel 2 y se sigue aumentando **sobre el flujo que ya hay**.
3. Y así hasta el máximo de horarios que pide alguien.

Un camino de aumento sale del origen y nunca vuelve a entrar a él, así que **nadie pierde un horario que recibió en un nivel anterior**: los caminos pueden mover a una persona de un horario a otro, pero no quitarle uno. Así, el segundo horario de alguien solo se entrega cuando ya se dio el primero a todos los que podían recibirlo.

Ejemplo: 4 horarios, Ana y Beto marcaron todos y pueden recibir hasta 4. En el nivel 1 cada uno recibe un horario; en el nivel 2, otro más. Resultado: Ana 2 y Beto 2, en vez de, por ejemplo, Ana 4 y Beto 0.

Los niveles nunca reducen la cobertura: el último nivel abre todas las aristas y termina con un flujo máximo.

### Equivalencia con un costo mínimo

Este reparto es exactamente el que da un **flujo máximo de costo mínimo** donde el k-ésimo horario de una persona cuesta k:

| Reparto | Costo |
|---|---|
| Ana 4, Beto 0 | 1 + 2 + 3 + 4 = 10 |
| Ana 3, Beto 1 | (1 + 2 + 3) + 1 = 7 |
| **Ana 2, Beto 2** | (1 + 2) + (1 + 2) = **6** |

La razón: los conjuntos de aristas del origen que pueden quedar llenas al mismo tiempo forman un *matroide* (un gammoide). En un matroide, el algoritmo voraz que toma los elementos de menor a mayor costo encuentra la solución de costo mínimo, y llenar por niveles es justamente ese algoritmo voraz (todas las aristas de un nivel cuestan lo mismo). Las pruebas lo comparan contra una implementación directa del costo mínimo.

Cuando hay asignación completa y la suma de los máximos de todos coincide con la de los cupos, todas las aristas del origen quedan llenas: cada persona recibe exactamente su máximo. Los niveles deciden cuando no se puede cubrir todo: reparten lo que falta en vez de dejar a una persona sin nada.

## Choques de horario

Antes de armar la red, los horarios de cada día se agrupan: dos horarios quedan en el mismo **grupo de choque** si sus intervalos se cruzan, aunque sea parcialmente. Cada persona tiene un nodo por grupo con capacidad 1, así que recibe a lo sumo un horario de cada grupo.

- Mismo bloque (por ejemplo, jueves 14:00 de los paralelos 1 y 2): chocan.
- 9:00 a 10:30 y 10:00 a 11:00: chocan.
- 9:00 a 10:30 y 10:30 a 12:00: **no** chocan (son consecutivos).
- El mismo bloque en días distintos: no chocan.

**Limitación:** el agrupamiento es encadenado. Si A choca con B y B con C, los tres quedan en un grupo aunque A y C no choquen. Nunca produce un choque, pero en ese caso raro puede dejar un cupo sin cubrir. Solo ocurre en planillas personalizadas con bloques solapados; en una planilla normal los bloques no se cruzan.

## Cómo se calcula

En cada nivel se usa el algoritmo de **Dinic**. En cada fase:

1. Un BFS desde el origen numera los nodos por distancia en la red residual (la red por niveles de Dinic).
2. Se satura esa red con caminos que solo avanzan de una distancia a la siguiente, recordando qué aristas ya se agotaron para no revisarlas de nuevo.
3. Se repite hasta que el BFS no alcanza el destino.

Como casi todas las capacidades son 1, cada nivel toma O(E·√V). El número de niveles es el máximo de horarios que pide alguien (normalmente 2 o 3).

### Por qué Dinic

El sistema recalcula la asignación **cada vez que un ayudante envía su disponibilidad**, para que el encargado reciba la asignación completa al final sin resolver conflictos a mano. Por eso el tiempo de cada cálculo importa.

La versión anterior usaba caminos más cortos sucesivos con Bellman-Ford (flujo de costo mínimo), que busca un camino por cada cupo y recorre toda la red en cada búsqueda. Medido con planillas al azar donde la suma de máximos coincide con la de cupos:

| Ayudantes / horarios | Bellman-Ford (antes) | Dinic por niveles |
|---|---|---|
| 100 / 48 | 41 ms | 11 ms |
| 300 / 96 | 305 ms | 26 ms |
| 1000 / 200 | 11,6 s | 0,1 s |
| 3000 / 400 | no termina en minutos | 0,5 s |

Dinic por niveles entrega la misma solución (misma cobertura y mismo reparto de carga), así que no se perdió nada al cambiar.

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
- **100 casos medianos al azar** (hasta 24 horarios y 27 ayudantes, algunos con grupos de choque encadenados) comparados con una implementación de referencia del flujo de costo mínimo: misma cobertura y mismo costo de carga.
- Un volumen mayor al esperado: 120 horarios y 400 ayudantes.
- 192 horarios y 1000 ayudantes con tantos cupos como máximos: cubre todo, cada persona recibe exactamente su máximo, y tarda menos de 1 segundo.
