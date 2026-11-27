# Entrenador y nutricionista con Claude — cómo montarlo

Cada domingo, este sistema planifica la semana siguiente a partir de tus datos de Garmin y de tus calendarios:
- entrenos paso a paso en Google Calendar,
- menús de toda la semana, batch cooking y lista de la compra,
- un resumen de cómo fue la semana anterior.

Entre semana puedes hablar con Claude como si fuera tu entrenador: recetas, cambios de última hora o análisis de una actividad.

> ⚠️ **Aviso de salud.** Esto es una herramienta personal, no consejo médico. No sustituye a un médico, a un entrenador ni a un dietista-nutricionista titulado. Si tienes una lesión, una enfermedad, un trastorno de la conducta alimentaria o dudas sobre si puedes hacer ejercicio intenso, consulta antes a un profesional. Las decisiones sobre tu entrenamiento y tu dieta son tuyas.

## Requisitos

- **App de escritorio de Claude** (pestaña Code), con tareas programadas. La tarea del domingo solo se ejecuta si el ordenador está encendido a esa hora.
- **Conector de Garmin.** Con otra marca de reloj, cambia en `01` y `03` las métricas que tu reloj no tenga (VFC, Body Battery, estado de entrenamiento…).
- **Conector de Google Calendar.**
- Todo está en español de España. Para usarlo en otro idioma, pide a Claude que traduzca los archivos.

## Qué hay en la carpeta

| Archivo | Para qué sirve | ¿Lo tienes que tocar? |
|---|---|---|
| `01_PERFIL_Y_REGLAS.md` | Tus datos, objetivos, horarios y reglas. Es el cerebro del sistema. | **Sí:** rellena todo lo que va entre `<…>` |
| `02_MODULO_CONVERSACION.md` | Cómo se comporta Claude cuando hablas con él. | No (salvo el tono, si quieres) |
| `03_MODULO_AUTOMATIZACION_SEMANAL.md` | El procedimiento que sigue la tarea del domingo. | Solo pon la `<FECHA DE ARRANQUE>` en el Paso 0 |
| `04_REGISTRO_SEMANAL.md` | Diario de semanas. Lo escribe la tarea del domingo. | Rellena el «Punto de partida» |
| `05_RECETAS_FAVORITAS.md` | Tus recetas con nota. Se va llenando solo. | Opcional: añade tus platos favoritos |
| `compra/tapers.md` | Sobras y tápers en casa. | No: díselo a Claude en el chat y lo apunta él |
| `ejemplos/01_PERFIL_EJEMPLO.md` | Un perfil ya relleno, con una atleta inventada, para que veas cómo queda. | No: es solo de referencia |

> 🔒 **Si clonas este repositorio para usarlo tú,** no subas a un repositorio público tu `01_PERFIL_Y_REGLAS.md` relleno ni tus registros: contienen datos de salud y horarios personales. Haz tu copia **privada**.

## Puesta en marcha (unos 30–45 minutos)

1. **Claude de escritorio** (app de Claude, pestaña Code) con esta carpeta abierta como carpeta de trabajo.
2. **Conectores** (en Ajustes → Conectores de la app):
   - **Garmin** (o el de tu reloj), para leer actividades, VFC, sueño, carga y peso.
   - **Google Calendar**.
3. **Crea en Google Calendar estos calendarios** con estos nombres exactos:
   - `Plan de Entrenamiento`
   - `Menús`
   - `Batch Cooking`
   - `VACACIONES` (opcional, pero recomendable)
4. **Rellena el perfil.** No hace falta que lo escribas a mano; pídele a Claude:

   > Hazme una entrevista, pregunta a pregunta, para rellenar `01_PERFIL_Y_REGLAS.md`. Saca de Garmin todo lo que puedas (edad, zonas de FC, VO2max, FC reposo, peso) y pregúntame solo lo demás.

5. **Crea la tarea programada** del domingo a las 17:00. Pídele a Claude:

   > Crea una tarea programada cada domingo a las 17:00 (Europe/Madrid) con esta carpeta como directorio de trabajo y esta instrucción: «Ejecuta el procedimiento de `03_MODULO_AUTOMATIZACION_SEMANAL.md` siguiendo `01_PERFIL_Y_REGLAS.md`».

6. **Primera prueba:** antes del primer domingo, pídele que ejecute la tarea a mano una vez y revisa lo que crea en los calendarios.

## Uso del día a día

- **Puntuar recetas:** en el evento del menú escribe «8 de 10» (o la nota que sea). Las de 7 o más pasan a favoritas; las de 5 o menos no vuelven a salir.
- **Carreras:** créalas en «Plan de Entrenamiento» con un título que empiece por `CARRERA` y pon km y desnivel en la descripción.
- **Cambios:** «el jueves no puedo», «tengo cena fuera el viernes», «me sobró lentejas»… díselo a Claude en el chat.
- **Planificar a mano:** si un domingo ya tienes la semana metida a mano en el calendario, la tarea la respeta y no la pisa. Solo toca los eventos que llevan la marca `[auto-plan …]`.

## Licencia

[MIT](LICENSE): puedes usarlo, copiarlo y adaptarlo libremente, citando el origen.
