# Prototipo

Prototipo navegable de la interfaz (T04). Muestra todas las pantallas del sistema para el encargado y el participante, en escritorio y celular, con el tema claro y oscuro. El patrón visual y las decisiones que salieron de revisarlo están en [[Diseño de Interfaz|Diseno-de-Interfaz]].

**Enlace:** https://claude.ai/artifact/LCYT6UQFCbYSmuEYv1vZ2y

> Si el enlace no abre, pídele al dueño del prototipo que lo comparta contigo.

## Cómo usarlo

- El lienzo muestra todas las pantallas. Se puede acercar, alejar y mover.
- Con **Play** se recorre el prototipo como si fuera la aplicación: los botones y pestañas llevan a la pantalla que corresponde.
- El botón de tema del encabezado cambia entre claro y oscuro en cualquier pantalla.
- Los datos son de ejemplo y nada se guarda.

## Mapa de navegación

![Mapa de navegación](images/flujo-prototipo.svg)

## Pantallas

### Escritorio

| # | Pantalla | Quién | Qué muestra |
|---|---|---|---|
| 1 | Ingreso | Todos | Correo y contraseña, enlace a registro. |
| 2 | Mis asignaciones | Todos | Tarjetas de las asignaciones con su rol y su estado; crear una asignación o unirse con un código. |
| 3 | Crear asignación | Encargado | Nombre y planilla de bloques: la USM predefinida o una copia para editar. |
| 4 | Horarios | Encargado | Grilla de bloques; cada bloque abre sus horarios (etiqueta y cantidad de ayudantes). Muestra el código para unirse y el botón *Generar asignación*. |
| 5 | Postulantes | Encargado | Participantes con su correo, máximo de ayudantías y horarios en que pueden; opción de quitar. |
| 6 | Resultados | Encargado | Tabla por horario con ayudante, estado y origen; ajustes a mano, *Volver a generar* y aviso si alguien cambió su disponibilidad. |
| 7 | Disponibilidad | Participante | Grilla para marcar bloques, con guardado automático. |
| 8 | Registro | Todos | Crear cuenta. |
| 9 | Unirse con código | Participante | Campo de código, con el error de código inexistente. |
| 10 | Editar planilla | Encargado | Bloques de una planilla copiada. |
| 11 | Confirmar volver a generar | Encargado | Diálogo que explica que se mantienen los ajustes manuales. |
| 12 | Quitar participante | Encargado | Diálogo de confirmación. |
| 13 | Tus ayudantías | Participante | Horarios que le tocaron y a quién avisar si no puede en alguno. |
| 14 | Salir de la asignación | Participante | Diálogo de confirmación. |

### Celular

| Pantalla | Qué cambia respecto del escritorio |
|---|---|
| Ingreso | Formulario a ancho completo. |
| Mis asignaciones | Tarjetas en una columna. |
| Disponibilidad | Un día a la vez, con botones para cambiar de día. |
| Tus ayudantías | Lista por día. |
| Resultados | Resumen arriba y una tarjeta por horario. |
