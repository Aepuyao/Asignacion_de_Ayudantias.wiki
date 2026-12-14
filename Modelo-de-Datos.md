Modelo de la base de datos de la versión 1, en Supabase (PostgreSQL). Cualquier usuario puede crear una asignación o unirse a una con su código.

![Diagrama entidad-relación del modelo de datos](images/modelo-de-datos.svg)

Cada flecha va de una clave foránea a la tabla que referencia (muchos → uno). En amarillo, las tablas que lee la generación de la asignación; con borde grueso, la que escribe.

## Tablas

| Tabla | Qué guarda |
|---|---|
| `usuario` | Perfil de cada cuenta de Supabase Auth. Se crea solo al registrarse. |
| `planilla` | Conjunto de bloques horarios. Sin dueño (`id_usuario` nulo) es predefinida y de solo lectura, como la de la USM. |
| `bloque` | Un bloque de una planilla: día (1 = lunes … 7 = domingo), hora de inicio y de término, y una `etiqueta` opcional con su nombre, como "1-2". |
| `asignacion` | Proceso de asignación creado por un encargado sobre una planilla. Tiene un `codigo` único de 8 caracteres para unirse, `generada_en` (última vez que se generó), un `plazo` opcional para registrar disponibilidad y `version_resultados`, que sube con cada cambio en `resultado` para guardar la asignación en línea sin pisar un cálculo de otra persona. |
| `horario` | Horario de ayudantía: un bloque de la planilla y cuántos ayudantes necesita (`cant_ayudantes`). La `etiqueta` opcional distingue horarios en el mismo bloque. Puede tener 0 cupos si su cupo se traspasó a otro horario. |
| `seleccion` | Participación de un usuario en una asignación. `cant_ayudantias` es el máximo de horarios que puede recibir; `disponibilidad_en`, la última vez que cambió su disponibilidad. |
| `seleccion_bloque` | Bloques que marcó el participante, **tengan horario o no**. Es la fuente de verdad de la disponibilidad: un bloque sin horario indica que la persona podría hacer ayudantía ahí si se necesita. |
| `seleccion_horario` | Horarios en que el participante puede hacer ayudantía. Se deriva de `seleccion_bloque` para los bloques que tienen horarios; es lo que lee el algoritmo. |
| `resultado` | Horarios en que quedó cada selección. `origen` indica si lo asignó el algoritmo (`automatica`) o el encargado (`manual`). |
| `exclusion` | Quitas manuales del encargado: esa persona no vuelve a ese horario al generar de nuevo. |
| `aviso` | Pedido a un participante para que marque bloques concretos (`bloques`). `origen` dice si lo pidió el `encargado` o el `sistema` (T24, para completar la asignación); cada persona tiene a lo más un aviso del sistema. `leido_en` queda nulo hasta que la persona lo abre. |

## Planilla USM

La base de datos trae la planilla predefinida **USM** (id `00000000-0000-4000-8000-000000000001`): bloques de 70 minutos con 15 minutos de descanso y almuerzo de 13:40 a 14:40, de lunes a viernes. Martes y jueves el bloque 7-8 es libre, así que no se incluye.

| Bloque | Inicio | Término |
|---|---|---|
| 1-2 | 08:15 | 09:25 |
| 3-4 | 09:40 | 10:50 |
| 5-6 | 11:05 | 12:15 |
| 7-8 | 12:30 | 13:40 |
| 9-10 | 14:40 | 15:50 |
| 11-12 | 16:05 | 17:15 |
| 13-14 | 17:30 | 18:40 |
| 15-16 | 18:55 | 20:05 |

## Reglas

1. **Unirse con un código:** el encargado entrega `asignacion.codigo`. Al ingresarlo se crea la `seleccion` del usuario, una sola por asignación.
2. **Máximo de ayudantías:** `seleccion.cant_ayudantias` parte en 1 y solo el encargado puede cambiarlo.
3. **Un horario, un bloque:** el bloque de un horario, de una marca de disponibilidad o de un aviso debe pertenecer a la planilla de su asignación. Si la asignación ya tiene horarios o disponibilidad registrada, no puede cambiar de planilla.
4. **Planillas propias:** las predefinidas no se editan. Para otros horarios, el encargado copia una planilla y edita o crea bloques en la copia.
5. **Sin mezclar asignaciones:** `seleccion_horario` y `resultado` guardan `id_asignacion` y la base de datos verifica que la selección y el horario sean de esa misma asignación.
6. **Sin choques:** nadie recibe dos horarios en el mismo bloque.
7. **Disponibilidad por bloque:** el participante marca bloques con `marcar_bloques`, que escribe en `seleccion_bloque` y, para los bloques con horarios, en `seleccion_horario`. Ninguna de las dos se escribe directamente desde la aplicación. Si el encargado crea un horario en un bloque, quienes ya lo habían marcado quedan disponibles para él, aunque antes no hubiera horarios ahí.
8. **Plazo informativo:** `asignacion.plazo` se muestra a los participantes, pero no les impide seguir cambiando su disponibilidad.
9. **Asignación en línea:** cada cambio de disponibilidad, de horarios, de máximos o ajuste manual recalcula la asignación automática a partir de la anterior y la guarda con `guardar_en_linea`. Nadie pierde ayudantías salvo quien desmarcó.

## Cómo lo usa el algoritmo

La asignación se resuelve como un problema de flujo máximo:

```
Origen ──(cant_ayudantias)──▶ Selección ──(si está en seleccion_horario)──▶ Horario ──(cant_ayudantes)──▶ Destino
```

Cada unidad de flujo que llega al destino es una fila en `resultado`. Los resultados `manual` entran como asignaciones fijas y las filas de `exclusion` quitan ese horario de la disponibilidad de la persona. Los detalles están en [[Algoritmo de Asignación|Algoritmo-de-Asignacion]].

## Permisos (RLS)

Todas las tablas tienen seguridad a nivel de fila. Los usuarios sin sesión no acceden a nada.

| Tabla | Encargado de la asignación | Participante |
|---|---|---|
| `asignacion`, `horario` | Crea y gestiona las suyas | Lectura |
| `planilla`, `bloque` | Gestiona las propias | Lectura de la que usa la asignación |
| `seleccion` | Cambia el máximo y elimina | Lectura de la suya; puede salir |
| `seleccion_bloque` | Lectura | Lectura de la suya; la cambia con `marcar_bloques` |
| `seleccion_horario` | Lectura | Lectura de la suya; la cambia con `marcar_bloques` |
| `resultado` | Gestiona | Lectura |
| `exclusion` | Gestiona | Sin acceso |
| `aviso` | Crea (solo con origen `encargado`), lee y borra | Lectura de los suyos; los marca como leídos |
| `usuario` | Ve a sus participantes | Ve al encargado; edita su nombre |

## Funciones para la aplicación

| Función | Qué hace |
|---|---|
| `unirse_asignacion(codigo)` | Une al usuario a una asignación con su código y devuelve su selección. |
| `copiar_planilla(id_planilla, nombre)` | Copia una planilla y sus bloques (con sus etiquetas) como planilla propia. El nombre es opcional. |
| `marcar_bloques(id_asignacion, bloques, marcar)` | Marca o desmarca bloques en la disponibilidad del usuario, tengan horario o no, y registra la fecha del cambio. |
| `resumen_bloques(id_asignacion)` | Cupos y cantidad de postulantes por bloque, sin revelar quiénes son. |
| `guardar_asignacion(id_asignacion, resultados)` | Reemplaza los resultados automáticos desde cero, mantiene los manuales y registra la fecha de generación. Solo el encargado. Desde T23 la aplicación ya no la usa: generar recalcula en línea. |
| `agregar_ayudante(id_horario, id_seleccion)` / `quitar_ayudante(…)` | Ajustes manuales del encargado; quitar deja una fila en `exclusion`. |
| `entrada_en_linea(id_asignacion)` | Datos para el algoritmo en línea (solo ids, sin nombres): horarios, disponibilidad sin exclusiones, resultados manuales y automáticos, la versión, la selección de quien llama y sus exclusiones. Desde T24, por persona: si marcó algún bloque (`registrada`) y sus exclusiones. Participantes y encargado. |
| `guardar_en_linea(id_asignacion, version, resultados, avisos)` | Reemplaza los resultados automáticos si la versión no cambió (si cambió, devuelve `false` y se recalcula). Rechaza resultados fuera de la disponibilidad o de las exclusiones, sobre cupos o máximos, con choques, o en que alguien distinto de quien llama pierda ayudantías. Si trae `avisos` (T24), sincroniza los avisos del sistema en la misma transacción. Participantes y encargado. |
| `traspasar_cupo(desde, hacia)` | Pasa un cupo de un horario a otro de la misma asignación. Solo el encargado. |
| `traspasar_a_bloque(desde, id_bloque)` | Crea un horario de un cupo en un bloque sin horario y resta uno al original; quienes marcaron el bloque quedan disponibles. Solo el encargado. |
| `asignar_fuera_de_disponibilidad(id_horario, id_seleccion)` | Crea un resultado manual en un horario que la persona no marcó y quita sus horarios automáticos que chocan. Solo el encargado. |
| `avisar_postulantes(id_asignacion, avisos, cambiar_plazo, plazo)` | Crea avisos con los bloques pedidos y, si se pide, cambia el plazo, en una sola transacción. Solo el encargado. |
| `bajar_cupo(id_horario)` | Quita un cupo a un horario. Solo el encargado. |
| `aplicar_plan(id_asignacion, traslados)` | Aplica un plan completo del reporte (T26): todos sus traslados (`[{desde, horario \| bloque, cupos}]`) en una sola transacción, con `traspasar_cupo` y `traspasar_a_bloque`. Los cupos a un mismo bloque quedan en un solo horario nuevo. Si algo falla (sin cupos, bloque que ya tiene horario), no se aplica nada. Solo el encargado. |
| `sincronizar_avisos_sistema(id_asignacion, avisos)` | Interna (T24): solo la llama `guardar_en_linea`. Deja vigentes exactamente los avisos del sistema dados (`[{s, bloques}]`), sin tocar los del encargado: crea, actualiza (vuelve a quedar sin leer si cambian los bloques) o retira. A cada persona le deja solo los bloques que podría tomar (con un horario con cupos del que no la sacaron) y que no marcó. Bajo el umbral del 70% o sin cupos por cubrir, los retira todos. |

## En el repositorio

- Migraciones: [`supabase/migrations/`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/tree/main/supabase/migrations)
- Datos de ejemplo para desarrollo local: [`supabase/seed.sql`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/supabase/seed.sql)
- Cómo aplicar la migración: sección "Base de datos" del [README](https://github.com/Aepuyao/Asignacion_de_Ayudantias#base-de-datos).
