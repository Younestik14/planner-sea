# Planner SEA

Aplicación web instalable para organizar los trabajos en grupo de 2º de **Sistemas Electrotécnicos y Automatizados** (CIFP Politécnico de Cartagena): tareas, plazos, diario del proyecto, material con presupuesto y cálculos eléctricos según el REBT.

**[▶ Abrir Planner SEA](https://younestik14.github.io/planner-sea/)**: funciona en el navegador, sin instalar nada.

![Inicio de Planner SEA](docs/capturas/planner-inicio.webp)

## Qué es

Planner SEA nació para dejar de coordinar los proyectos de clase entre grupos de WhatsApp, documentos sueltos y hojas de cálculo. Cada proyecto tiene su tablero de tareas por fases, su cronograma, su diario y su lista de material con presupuesto. Así, cada compañero ve de un vistazo qué le toca y para cuándo.

Se puede instalar en el móvil como una app. Los datos se guardan en una base de datos en la nube (Supabase), así que todo el grupo ve los cambios al momento. Se entra con la cuenta de Google, y el administrador aprueba a cada persona.

Incluye además **Cálculos SEA**, un asistente de cálculos eléctricos de baja tensión que muestra la fórmula, la tabla de la norma y si el resultado cumple.

## Capturas

| Tablero del proyecto | Cronograma |
|---|---|
| ![Tablero](docs/capturas/planner-tablero.webp) | ![Cronograma](docs/capturas/planner-cronograma.webp) |
| **Material y presupuesto** | **Cálculos SEA** |
| ![Material](docs/capturas/planner-material.webp) | ![Cálculos](docs/capturas/planner-calculos.webp) |

*Las capturas usan datos de ejemplo.*

## Cómo se usa

1. **Entra con tu cuenta de Google.** Abre la web y pulsa «Entrar con Google». La primera vez escribe tu nombre real y espera a que el administrador te acepte.
2. **Instálala en el móvil.** En Chrome o Edge: menú → «Instalar aplicación». En iPhone, con Safari: Compartir → «Añadir a pantalla de inicio».
3. **Elige tu proyecto.** En la barra lateral aparecen los proyectos activos, con su progreso y su fecha de entrega.
4. **Crea y reparte tareas.** En el Tablero pulsa «Agregar tarea» y ponle prioridad, fecha y responsables. Arrástrala entre columnas según avance.
5. **Apunta horas y escribe en el Diario.** Cada tarea registra el tiempo dedicado. El Diario sirve para avisos, encuestas y reuniones con confirmación de asistencia.
6. **Lleva el material y el presupuesto.** En Material añade cada artículo con cantidad, precio y proveedor. Se puede importar y exportar a Excel y sacar el presupuesto en PDF.
7. **Haz los cálculos.** Abre «Cálculos SEA», elige el cálculo y sigue los pasos. Cada resultado indica si cumple y con qué ITC.

## Qué hace

- Tablero, lista, cronograma y calendario por proyecto
- Mis tareas, tablón de clase, horario y apuntes
- Diario con avisos, encuestas y reuniones
- Horas apuntadas y participación de cada miembro
- Material, entregables, incidencias, planos y decisiones
- Estadísticas, historial y papelera
- Cálculos REBT: sección de una línea, previsión de cargas, protección, diámetro de tubos, puesta a tierra, compensación de reactiva y cortocircuito
- Instalable (PWA), con modo oscuro y aviso cuando no hay conexión

## Hecho con

HTML · CSS · JavaScript · Supabase · PWA (service worker) · GitHub Pages
