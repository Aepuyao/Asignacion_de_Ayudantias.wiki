Modelo de la base de datos de la versión 1, en Supabase (PostgreSQL). Cualquier usuario puede crear una asignación o unirse a una con su código.

![Diagrama entidad-relación del modelo de datos](images/modelo-de-datos.svg)

Cada flecha va de una clave foránea a la tabla que referencia (muchos → uno). En amarillo, las tablas que lee el algoritmo; con borde grueso, la que escribe.

## Tablas

| Tabla | Qué guarda |
|---|---|
| `usuario` | Perfil de cada cuenta de Supabase Auth. Se crea solo al registrarse. |
| `planilla` | Conjunto de bloques horarios. Sin dueño (`id_usuario` nulo) es predefinida y de solo lectura, como la de la USM. |
| `bloque` | Un bloque de una planilla: día (1 = lunes … 7 = domingo), hora de inicio y de término. |
| `asignacion` | Proceso de asignación creado por un encargado sobre una planilla. Tiene un `codigo` único de 8 caracteres para unirse. |
| `horario` | Horario de ayudantía: un bloque de la planilla y cuántos ayudantes necesita (`cant_ayudantes`). La `etiqueta` opcional distingue horarios en el mismo bloque. |
| `seleccion` | Participación de un usuario en una asignación. `cant_ayudantias` es el máximo de horarios que puede recibir. |
| `seleccion_horario` | Horarios en que el participante puede hacer ayudantía. |
| `resultado` | Horarios en que quedó cada selección. `origen` indica si lo asignó el algoritmo (`automatica`) o el encargado (`manual`). |

## Reglas

1. **Unirse con un código:** el encargado entrega `asignacion.codigo`. Al ingresarlo se crea la `seleccion` del usuario, una sola por asignación.
2. **Máximo de ayudantías:** `seleccion.cant_ayudantias` parte en 1 y solo el encargado puede cambiarlo.
3. **Un horario, un bloque:** el bloque de un horario debe pertenecer a la planilla de su asignación. Si la asignación ya tiene horarios, no puede cambiar de planilla.
4. **Planillas propias:** las predefinidas no se editan. Para otros horarios, el encargado copia una planilla y edita o crea bloques en la copia.
5. **Sin mezclar asignaciones:** `seleccion_horario` y `resultado` guardan `id_asignacion` y la base de datos verifica que la selección y el horario sean de esa misma asignación.
6. **Sin choques:** nadie recibe dos horarios en el mismo bloque.

## Cómo lo usa el algoritmo

La asignación se resuelve como un problema de flujo máximo:

```
Origen ──(cant_ayudantias)──▶ Selección ──(si está en seleccion_horario)──▶ Horario ──(cant_ayudantes)──▶ Destino
```

Cada unidad de flujo que llega al destino es una fila en `resultado`.

## Permisos (RLS)

Todas las tablas tienen seguridad a nivel de fila. Los usuarios sin sesión no acceden a nada.

| Tabla | Encargado de la asignación | Participante |
|---|---|---|
| `asignacion`, `horario` | Crea y gestiona las suyas | Lectura |
| `planilla`, `bloque` | Gestiona las propias | Lectura de la que usa la asignación |
| `seleccion` | Cambia el máximo y elimina | Lectura de la suya; puede salir |
| `seleccion_horario` | Lectura | Agrega y quita los suyos |
| `resultado` | Gestiona | Lectura |
| `usuario` | Ve a sus participantes | Ve al encargado; edita su nombre |

## Funciones para la aplicación

| Función | Qué hace |
|---|---|
| `unirse_asignacion(codigo)` | Une al usuario a una asignación con su código y devuelve su selección. |
| `copiar_planilla(id_planilla, nombre)` | Copia una planilla y sus bloques como planilla propia. El nombre es opcional. |

## En el repositorio

- Migración: [`supabase/migrations/20261205120000_modelo_datos.sql`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/supabase/migrations/20261205120000_modelo_datos.sql)
- Datos de ejemplo para desarrollo local: [`supabase/seed.sql`](https://github.com/Aepuyao/Asignacion_de_Ayudantias/blob/main/supabase/seed.sql)
- Cómo aplicar la migración: sección "Base de datos" del [README](https://github.com/Aepuyao/Asignacion_de_Ayudantias#base-de-datos).
