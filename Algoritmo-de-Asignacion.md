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

Además, como la asignación se arma **en línea** mientras los postulantes registran su disponibilidad, el mismo módulo:

- Recalcula de forma **incremental**: quien ya tenía ayudantías no las pierde cuando llega otra persona (gana quien llega primero).
- Le dice a cada postulante **qué bloques le convendría marcar** si su disponibilidad no alcanza.
- Si quedan cupos sin cubrir, le entrega al encargado **propuestas verificadas** para completarlos.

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

## Asignación en línea

Cada vez que un postulante cambia su disponibilidad se vuelve a calcular, pero **no desde cero**: la asignación anterior entra como flujo inicial y Dinic por niveles solo la aumenta. Como un camino de aumento nunca le quita flujo a una arista del origen, **nadie recibe menos ayudantías que antes**: a lo más se le cambia de horario, siempre dentro de lo que marcó. La cobertura sigue siendo máxima.

Recalcular desde cero podría sacar a alguien que ya tenía su lugar: si Ana tiene lunes 8:15 y llega Nico, que solo puede el lunes 8:15, la cobertura es la misma con cualquiera de los dos. El cálculo incremental mantiene a Ana.

Antes de calcular se descartan las asignaciones anteriores que ya no son válidas: la persona desmarcó el horario, el horario bajó sus cupos, chocan con un ajuste manual o pasan el máximo de la persona.

El costo de esta regla es que favorece a quien llega primero. Cuando todo se puede cubrir da lo mismo, porque cada persona recibe exactamente su máximo.

### Cómo se guarda (T21)

El participante no puede leer la disponibilidad de los demás ni escribir resultados, así que la aplicación lo hace con dos funciones de la base de datos:

1. `entrada_en_linea` entrega los datos (solo ids) y la `version_resultados` actual.
2. La aplicación calcula con `asignarIncremental`, partiendo de los resultados automáticos guardados.
3. `guardar_en_linea` guarda si la versión sigue igual. Si otra persona guardó entremedio, devuelve `false` y se repite desde el paso 1 (hasta 4 veces).

Como cualquier participante puede llamar a `guardar_en_linea`, la base de datos revisa el resultado: dentro de la disponibilidad y sin exclusiones, sin pasar cupos ni máximos, sin choques, y sin que nadie (salvo quien llama, que pudo desmarcar) quede con menos ayudantías válidas que antes. Se recalcula al marcar o desmarcar bloques, al crear, editar o borrar horarios, al cambiar un máximo y tras cada ajuste manual.

Con el mismo cálculo, el postulante ve **"Te podemos asignar X de Y ayudantías"** sin que se le muestren horarios, que todavía pueden cambiar. Si X < Y, se le destacan los bloques de `bloquesQueAyudan`; también se destacan los bloques que aún necesitan ayudantes.

## Bloques que le convienen al postulante

Si a una persona no se le pueden asignar todas sus ayudantías, el sistema le muestra los bloques que, si los marca, le darían una más. Para cada bloque que no marcó, se agregan sus aristas a la red y se busca un camino en la red residual **desde la persona** (sin pasar por el origen) hasta el destino. Ese camino le da una ayudantía más sin quitarle ninguna a nadie, y ya considera los choques y los movimientos en cadena (otra persona que se cambia de horario para dejarle el suyo).

## Propuestas para completar la asignación

Para cada horario con cupos sin cubrir, el encargado recibe propuestas que cubren **un cupo más**. Todas se calculan sobre la red residual del flujo máximo, así que son exactas: aplicada cualquiera de ellas, la cobertura sube en 1 y nadie pierde ayudantías. Se resuelve de a un cupo: tras aplicar una, se recalcula.

| Propuesta | Cuándo sirve | Cómo se calcula |
|---|---|---|
| **Traspasar el cupo** a otro horario del encargado | Al horario de destino se llega desde el origen en la red residual: alguien con capacidad libre puede tomarlo, directamente o en cadena | Un BFS desde el origen sirve para todos los horarios sin cubrir |
| **Traspasar el cupo a un bloque propuesto** (un bloque sin horario que marcaron postulantes) | Agregando un horario de un cupo en ese bloque, conectado a quienes lo marcaron, hay un camino de aumento | Una búsqueda por bloque, con aristas temporales |
| **Asignar fuera de disponibilidad** | A la persona se llega desde el origen: tiene capacidad libre o puede ceder su lugar a otra | Si la persona ya marcó algo que choca con el horario, se prueba en la red con aristas temporales |
| **Avisar y dar más plazo** | Personas a las que se llega desde el origen y bloques desde los que se llega al horario sin cubrir | Un BFS inverso por horario sin cubrir |
| **Bajar el cupo** | Siempre | La asignación queda completa en el papel |

Cada propuesta trae sus **movimientos**: quién pasa de qué horario a cuál. Por ejemplo, "Caro toma Lun 8:15; Ana pasa de Lun 8:15 a Vie 17:00 (fuera de su disponibilidad)". Dentro de cada tipo se ordenan por menos movimientos y, los traspasos, por cercanía al horario original (mismo día primero, luego la diferencia de hora). Por defecto se entregan las 5 mejores de cada tipo.

Si un bloque propuesto choca con horarios de dos grupos de choque distintos de una persona, esa persona no se considera para ese bloque: no se puede representar sin rehacer los grupos. Es una omisión conservadora que solo puede ocurrir en planillas con bloques solapados.

### Cómo se aplican (T23)

En la pestaña Resultados, el encargado ve una tarjeta por horario sin cubrir con un diagnóstico (cuántas personas lo marcaron y cuántas ya están ahí) y las propuestas en el orden de `proponerSoluciones`, con sus movimientos y la cobertura que dejarían. Las propuestas de asignar fuera de disponibilidad no devuelven a nadie a un horario del que el encargado lo sacó.

Cada propuesta se aplica con una función de la base de datos, atómica y solo para el encargado (`traspasar_cupo`, `traspasar_a_bloque`, `asignar_fuera_de_disponibilidad`, `avisar_postulantes`, `bajar_cupo`). La función solo cambia cupos, horarios, resultados manuales o avisos; los movimientos en cadena los hace el recálculo en línea que viene después, y el reporte se vuelve a armar.

Generar la asignación también recalcula en línea a partir de la actual (nadie pierde lo que tenía) y registra la fecha; desde ese momento los participantes ven sus horarios.

## Avisos automáticos (T24)

Cuando ya se registró buena parte de los ayudantes y quedan cupos sin cubrir, el sistema avisa por sí solo a quienes pueden ayudar a completar la asignación. Se considera **registrado** quien marcó al menos un bloque, y los avisos empiezan cuando la suma de los máximos de ayudantías de los registrados llega al **70% de los cupos totales**. El aviso no bloquea a nadie.

A cada persona se le piden los bloques con horarios que no marcó y que, si marca **cualquiera** de ellos, cubren un cupo más sin que nadie pierda ayudantías: por sí misma o cediendo su lugar a otra, en cadena. Se calcula con la red residual de la asignación actual: todo camino de aumento termina en un horario con cupos libres, así que basta con ver si desde el bloque se llega al destino y si a la persona se llega desde el origen (dos búsquedas para todos). Si el bloque choca con algo que la persona ya marcó, se prueba en la red con aristas temporales. No se piden horarios de los que el encargado sacó a la persona.

En cada recálculo en línea, los avisos se guardan junto con el resultado en `guardar_en_linea`, en la misma transacción y con la misma versión: un cálculo con datos viejos no pisa los avisos de uno más nuevo, y nadie puede cambiarlos sin guardar un resultado válido. Queda a lo más un aviso vigente por persona: se actualiza si cambian los bloques pedidos y se retira cuando ya no hace falta (cupo cubierto o bloques ya marcados). Los avisos del encargado no se tocan. La base de datos vuelve a revisar el umbral, que falten cupos y que la persona pueda tomar un horario en cada bloque pedido.

## Planes completos (T25)

Las propuestas cubren de a un cupo. Un **plan** traslada a la vez todos los cupos sin cubrir que se pueda y deja la mayor cobertura posible, sin que nadie pierda ayudantías ni quede fuera de su disponibilidad. El total de cupos no cambia: cada cupo agregado sale de un horario donde sobra. Hay tres tipos:

| Tipo | Destinos de los cupos trasladados |
|---|---|
| **Predefinidos** | Horarios que definió el encargado |
| **Propuestos** | Bloques sin horario que marcaron postulantes (se crean horarios nuevos) |
| **Mixtos** | Al menos un horario predefinido y al menos un bloque propuesto |

Se resuelve con un flujo de costo mínimo sobre la asignación actual:

```
origen ─▶ selección ─▶ grupo ─▶ punto ─▶ destino ─▶ sumidero
                                  └──▶ reubicar ──┘
```

Un punto es un horario o un bloque propuesto. Del horario al destino caben sus cupos libres; a "reubicar" llegan los cupos que el plan agrega a cada punto (sin límite), y del destino al sumidero caben los cupos totales, así que por cada cupo agregado sobra uno en otro horario. La asignación actual es el flujo inicial y queda **congelada** en las aristas del origen: lo que cada persona ya tiene no se puede quitar. El costo ordena, en este orden: repartir la carga, trasladar pocos cupos, trasladarlos cerca de los horarios sin cubrir y mover a pocas personas.

Los **mixtos** necesitan un cupo trasladado de cada clase. Se prueba cada horario como destino, del más barato al más caro (hasta 12): primero se llena ese horario y se le fuerza un cupo de más, después se fuerza un cupo a algún bloque, y ambos quedan fijos. Forzar un cupo es aumentar el flujo por esa arista o, si ya es máximo, redirigirlo por un ciclo que la contiene sin cambiar el total.

Se entregan hasta 3 planes por tipo, **distintos en sus destinos**: cada plan penaliza los destinos que usaron los anteriores. Si ningún plan cubre todo, se entrega el mejor parcial con los cupos que **faltan**. Un tipo que no puede mejorar la cobertura no trae planes.

Cada plan trae sus **traslados** (qué cupo pasa de qué horario a cuál) y sus **movimientos** (quién deja qué horario y cuál recibe, o quién recibe uno más).

### Reporte y aplicar un plan (T26)

En la pestaña Resultados, el encargado genera el reporte a pedido ("Generar reporte"). Tiene tres secciones:

1. **Diagnóstico:** los horarios sin cubrir, con cuántos faltan y por qué, y los ayudantes con menos ayudantías que su máximo (primero quienes no tienen ninguna, indicando si no han marcado disponibilidad).
2. **Planes con horarios predefinidos:** hasta 3 planes distintos que trasladan cupos entre horarios del encargado.
3. **Planes con horarios propuestos por los ayudantes:** hasta 3 planes con solo bloques propuestos y hasta 3 mixtos, en grupos separados.

Cada plan muestra sus traslados, quiénes se mueven y la cobertura que logra; si es parcial, cuántos cupos quedan sin cubrir. El reporte también dice cuántos avisos del sistema hay vigentes. Si la asignación está completa, lo indica y no trae planes.

"Aplicar este plan" llama a `aplicar_plan`, que hace todos los traslados en una sola transacción con `traspasar_cupo` y `traspasar_a_bloque` (los cupos que van a un mismo bloque quedan en un solo horario nuevo). Después se recalcula la asignación en línea, que hace los movimientos de personas: como el plan ya es un flujo válido en que nadie pierde, el recálculo logra al menos su cobertura. Ya no se proponen asignar fuera de disponibilidad, bajar cupos ni avisar a mano: los avisos son automáticos (T24) y los ajustes manuales siguen en "Ajustar".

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

Para la asignación en línea y las propuestas:

```ts
import {
  asignarIncremental,
  bloquesQueAyudan,
  proponerSoluciones,
} from "@/lib/asignacion/algoritmo";

const entrada = { horarios, selecciones, fijas, previas }; // previas: la asignación automática actual

asignarIncremental(entrada);          // mismo formato que asignar; nadie pierde ayudantías respecto de previas
bloquesQueAyudan(entrada, idSeleccion, excluidos); // → ["id_bloque", …], ordenados por día y hora
proponerSoluciones(entrada, { bloquesPropuestos, limite: 5 });
// → [{ idHorario, faltan, propuestas: [{ tipo: "traspasar", hacia, movimientos, cobertura }, …] }]
```

Para los planes completos:

```ts
import { planesCompletos } from "@/lib/asignacion/planes";

planesCompletos(entrada, { bloquesPropuestos, tipos: ["predefinidos", "propuestos", "mixtos"], cantidad: 3 });
// → [{ tipo, traslados: [{ desde, hacia, cupos }], movimientos: [{ idSeleccion, desde, hacia }], cobertura, faltan }, …]
// hacia es { idHorario } o { idBloque }; desde null en un movimiento = recibe una ayudantía más
```

Para los avisos automáticos:

```ts
import { avisosParaCompletar } from "@/lib/asignacion/algoritmo";
import { alcanzaUmbralAvisos } from "@/lib/asignacion/en-linea";

avisosParaCompletar(entrada, excluidosPorPersona); // → [{ idSeleccion, bloques: ["id_bloque", …] }, …]
alcanzaUmbralAvisos({ horarios, selecciones, registradas }); // true desde el 70%
```

`excluidos` (opcional) son los horarios de los que el encargado sacó a la persona: no se le sugieren. `bloquesPropuestos` son los bloques sin horario de `seleccion_bloque`, con quiénes los marcaron. Para agrupar horarios en bloques se usa `idBloque` de cada horario (si falta, el día y la hora de inicio).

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

En [`src/lib/asignacion/incremental.test.ts`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/src/lib/asignacion/incremental.test.ts), para la asignación en línea y las propuestas:

- **Asignación en línea simulada** en 60 casos de 40 postulantes que llegan de a poco: en cada paso nadie pierde ayudantías y la cobertura es la máxima.
- Previas que ya no son válidas (desmarcadas, horario lleno, choques, sobre el máximo, ids desconocidos).
- **300 casos chicos al azar** de bloques que ayudan, comparados con una búsqueda exhaustiva de todas las asignaciones en que la persona recibe una más y nadie recibe menos.
- **300 casos chicos al azar** de propuestas: cada propuesta se aplica y se verifica que la cobertura suba en 1 sin que nadie pierda, y se compara con recalcular el máximo para cada traspaso, bloque, persona y aviso posible: no sobra ni falta ninguna.
- Casos puntuales: movimientos en cadena, choques con lo que la persona ya tiene, bloques que chocan con dos grupos, orden y límite.
- Bloques que ayudan sin sugerir horarios excluidos por el encargado.
- Con 1000 postulantes: la asignación incremental tarda menos de 100 ms y las propuestas menos de 1 segundo (medido: unos 20–70 ms y 250 ms con 57 horarios sin cubrir).

Para los avisos automáticos, en `incremental.test.ts` y `en-linea.test.ts`:

- **300 casos chicos al azar** comparados con una búsqueda exhaustiva: a cada persona se le piden exactamente los bloques que, marcados, suben la cobertura sin que nadie pierda (durante el desarrollo, 3000 casos sin diferencias).
- Casos puntuales: avisos directos y cediendo el lugar, exclusiones del encargado, asignación completa.
- El umbral justo bajo y sobre el 70%, sin cupos y sin pedir avisos.
- Con 1000 postulantes, los avisos en menos de 1 segundo (medido: unos 90 ms).

En [`src/lib/asignacion/planes.test.ts`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/src/lib/asignacion/planes.test.ts), para los planes completos:

- Cada plan se aplica y se verifica que el total de cupos no cambia, que nadie pierde ayudantías ni queda fuera de su disponibilidad o con choques, que se respetan los cupos y la cobertura informada, y que cada tipo usa solo sus destinos.
- **300 casos chicos al azar** comparados con una búsqueda exhaustiva: cada tipo logra la mejor cobertura posible, y no trae planes si no puede mejorarla. Durante el desarrollo se probaron 15.000 casos con otras semillas, sin diferencias.
- Casos puntuales: traslado a un horario, a un bloque con movimiento en cadena, mixto, sin mixto posible, planes distintos, plan parcial, fijas y quien llegó primero.
- Cada plan de los 300 casos se aplica como lo hace la base de datos y se recalcula en línea: se logra exactamente la cobertura que promete.
- Con 1000 postulantes, los tres tipos en menos de 1 segundo (medido: unos 400 ms).

En [`src/lib/asignacion/en-linea.test.ts`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/src/lib/asignacion/en-linea.test.ts), para lo que ve el postulante: lectura de `entrada_en_linea`, "X de Y" con ajustes manuales, bloques sugeridos y con falta, y el cálculo completo con 1000 postulantes en menos de 1 segundo.

En [`src/lib/asignacion/reporte.test.ts`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/src/lib/asignacion/reporte.test.ts) y [`src/lib/propuestas/vista.test.ts`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/src/lib/propuestas/vista.test.ts), para el reporte: diagnóstico, exclusiones, bloques propuestos, asignación completa y la redacción de cada tipo de propuesta.
