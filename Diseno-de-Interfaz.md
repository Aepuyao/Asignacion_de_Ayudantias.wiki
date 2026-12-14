# Diseño de Interfaz

Esta página describe el patrón visual que siguen todas las pantallas del sistema y las decisiones de diseño que tomamos al revisar el [[prototipo|Prototipo]]. Sirve como referencia al construir la interfaz (T06–T09, T11, T13, T14).

## Estructura de las páginas

Todas las pantallas de escritorio comparten la misma estructura, de arriba hacia abajo:

1. **Encabezado:** nombre del sistema, correo de la sesión, botón de tema (claro/oscuro) y *Cerrar sesión*.
2. **Ruta de navegación:** por ejemplo `Mis asignaciones › Ayudantías Cálculo I`.
3. **Título y descripción:** un título corto y una línea que explica qué se hace en la pantalla.
4. **Pestañas** (solo encargado, dentro de una asignación): *Horarios*, *Postulantes* y *Resultados*. Son tres vistas de la misma asignación, no páginas separadas.
5. **Contenido principal** a la izquierda y **panel lateral** a la derecha con el resumen (código de la asignación, cupos, avance) y las acciones principales.

En el celular el panel lateral pasa debajo del contenido y la grilla muestra **un día a la vez**, con botones para cambiar de día.

## Grilla de horarios

La grilla es el componente central: columnas de lunes a viernes y filas por bloque USM (`1-2` … `15-16`, ver [[Modelo de Datos|Modelo-de-Datos]]). Cada celda muestra la etiqueta del bloque y su hora. Los estados dependen de la pantalla:

| Pantalla | Estados de la celda |
|---|---|
| Horarios (encargado) | *Sin horario*, *Postulantes suficientes* (primario), *Faltan postulantes* (aviso) |
| Disponibilidad (participante) | *Disponible para marcar*, *Marcado* (primario con marca), *Sin horarios* (atenuado, el encargado no definió horarios ahí) |
| Ambas | *Bloque libre* (rayado, no se puede usar): martes y jueves `7-8` |

En *Horarios*, al hacer clic en un bloque se abren sus horarios para crearlos o editarlos (etiqueta opcional y cantidad de ayudantes). *Resultados* no usa la grilla sino una tabla por horario con su estado (*Cubierto* / *Sin cubrir*) y su origen (*Automática* / manual).

Cada celda es un botón con `aria-pressed`, así que se puede marcar con teclado y los lectores de pantalla anuncian su estado. Debajo de la grilla siempre hay una leyenda con los estados.

## Avisos y confirmaciones

- **Banda de aviso** (color *aviso*) sobre el contenido, para estados que el usuario debe conocer pero que no lo bloquean. Ejemplo: "El encargado ya generó la asignación" en Disponibilidad, o "Ayudante B cambió su disponibilidad después de generar" en Resultados.
- **Diálogo de confirmación** para acciones que borran o reemplazan datos: volver a generar, quitar a un participante y salir de una asignación. El diálogo dice qué se pierde y qué se mantiene, y el botón destructivo nombra la acción ("Quitar participante", no "Aceptar").
- **Errores de formulario** junto al campo, con texto que explica cómo corregirlo (por ejemplo, un código de asignación que no existe).

## Paleta

![Paleta de colores](images/paleta.svg)

| Uso | Claro | Oscuro |
|---|---|---|
| Fondo | `#F1F5F7` | `#0F141A` |
| Superficie (tarjetas, celdas) | `#FFFFFF` | `#171E26` |
| Texto | `#0F141A` | `#E8EEF2` |
| Texto secundario | `#4A5B69` | `#9FB0BD` |
| Borde | `#D3DCE2` | `#2A3644` |
| Primario (acciones, marcado) | `#0B6B52` | `#5EE0B5` |
| Aviso | `#B7791F` | `#F2B84B` |

Primario y aviso se diferencian también por luminosidad y siempre van acompañados de texto, no solo de color, para quienes no distinguen verde de ámbar. En el código los colores están en `src/app/globals.css` como variables de shadcn/ui (`--primary`, `--warning`, etc.).

## Tipografía

- **Títulos:** Sora 700. 32 px el título de página, 28 px en celular y 18 px los títulos de tarjeta.
- **Texto:** Source Sans 3, 16 px con interlineado 1.5.
- **Números** (cupos, horas, códigos) con cifras tabulares para que las columnas queden alineadas.

## Componentes

- **Botones** de 46 px de alto. Uno primario por pantalla; el resto, secundarios con borde.
- **Campos de texto** de 48 px de alto con texto de 17 px, para que sean cómodos en celular.
- **Tarjetas** con radio de 12 px y borde de 1 px.
- **Etiqueta de rol** ("Encargado" o "Participante") en cada tarjeta de *Mis asignaciones*.
- **Barra de avance** segmentada para cupos cubiertos.

## Accesibilidad

- Áreas táctiles de al menos 44 × 44 px.
- Foco visible con contorno de 3 px en color primario.
- Estado de las celdas con `aria-pressed` y texto, no solo color.
- Se respeta `prefers-reduced-motion`: sin animaciones si el sistema lo pide.

## Decisiones tomadas

Las tomamos el 6 de diciembre de 2026 al revisar el prototipo.

| # | Decisión | Motivo | Afecta |
|---|---|---|---|
| 1 | Tema claro y oscuro con selector; por defecto sigue la preferencia del sistema. | Se usa de día y de noche, y en celular. | Todas las pantallas |
| 2 | La disponibilidad se marca **por bloque**: al marcar un bloque se guardan todos los horarios de ese bloque en `seleccion_horario`. | El participante piensa en "el martes 3-4", no en horarios individuales. | T08, T09 |
| 3 | **Guardado automático** al marcar, sin botón *Guardar*. | Evita perder cambios por olvido. | T09 |
| 4 | Después de generar, el participante **puede seguir cambiando** su disponibilidad. Ve un aviso, y el encargado ve que hubo cambios y decide si vuelve a generar. | No bloquear a nadie; el encargado mantiene el control. | T09, T11, T14 |
| 5 | **Volver a generar mantiene los ajustes manuales** del encargado y, desde T23, recalcula a partir de la asignación actual: nadie pierde las ayudantías que ya tiene. | No perder trabajo hecho a mano ni quitarle su lugar a quien llegó primero. | T13, T15, T23 |
| 6 | La planilla USM va de lunes a viernes, sin sábado. | Así es el horario de la universidad. | T05 |
| 7 | El postulante ve **"Te podemos asignar X de Y ayudantías"**, pero no en qué horarios. | La asignación en línea todavía puede moverlo de horario; mostrarlos crearía expectativas. | T21 |
| 8 | Si X < Y, se destacan **en verde los bloques que le darían una más**; en amarillo, los que necesitan ayudantes. Los bloques ya cubiertos se ven normales y las celdas no muestran cuántos postulantes hay. | Guiar sin desincentivar: marcar más bloques siempre ayuda a armar la asignación. | T21 |
| 9 | Los **bloques sin horario se pueden marcar** (borde punteado, "Podría hacer ayudantía aquí si se necesita"). | Le da al encargado alternativas cuando falta gente. | T21, T22 |
| 10 | Los **avisos del encargado** aparecen en un panel con contador de nuevos; al abrir uno se destacan con contorno los bloques que pide y queda leído. El plazo se muestra en el encabezado. | Aviso, no bloqueo. | T21 |
| 11 | Los **avisos del sistema** aparecen en el mismo panel, con un texto que explica que son para completar la asignación ("si marcas cualquiera de estos bloques, se cubre un cupo más"). Al marcar uno de sus bloques, el aviso deja de mostrarse. | El sistema resuelve solo lo que puede, sin trabajo del encargado. | T24 |
| 12 | El **reporte** se genera a pedido y tiene tres secciones (diagnóstico, planes con horarios predefinidos, planes con bloques propuestos y mixtos). Cada plan se aplica completo con un clic, tras confirmar. | El encargado hace el mínimo trabajo: elige un plan, no resuelve cupo por cupo. | T26 |
| 11 | En Resultados, el encargado ve **"Completar la asignación"**: una tarjeta por horario sin cubrir con diagnóstico y propuestas (3 visibles, el resto en "Ver más"). Se aplica una por vez y el reporte se recalcula. *Bajar cupo* pide confirmación; *Avisar* permite cambiar el plazo en el mismo paso. | El encargado decide con propuestas ya verificadas, sin resolver conflictos a mano. | T23 |
| 12 | El encargado ve la asignación **antes de generarla**, marcada como tentativa; los participantes ven sus horarios solo después de generar. | Se arma en línea; generar es publicar. | T21, T23 |
