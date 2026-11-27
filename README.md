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
2. **Conectores:**
   - **Garmin**, para leer actividades, VFC, sueño, carga y peso. No viene de serie en Claude: sigue los pasos de [Cómo conectar Garmin](#cómo-conectar-garmin).
   - **Google Calendar**, desde Ajustes → Conectores de la app.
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

## Cómo conectar Garmin

Claude no trae un conector de Garmin de serie. Se usan conectores gratuitos de código abierto (servidores MCP) que se instalan en tu ordenador. Hay dos opciones y se pueden usar juntas:

| | **A · Garmin Personal MCP** (recomendado) | **B · Garmin MCP (Taxuspt)** (opcional) |
|---|---|---|
| Proyecto | [Mason-Levyy/garmin-personal-mcp](https://github.com/Mason-Levyy/garmin-personal-mcp) | [Taxuspt/garmin_mcp](https://github.com/Taxuspt/garmin_mcp) |
| Cómo entra en Garmin | **API oficial** de Garmin, con una clave que creas y puedes revocar. **No usa tu contraseña.** | Con tu email y contraseña de Garmin, mediante una librería no oficial. |
| Qué lee | Actividades, sueño, VFC, Body Battery, estrés, FC, peso… Solo lectura. | Casi todo, incluido **estado de entrenamiento, carga aguda/crónica y VO2max**, que la opción A puede no dar. |
| Riesgo | Bajo. | Puede dejar de funcionar cuando Garmin cambia su inicio de sesión. |

**Con la A basta para empezar.** Añade la B solo si quieres que las decisiones del domingo tengan en cuenta el estado y la carga de entrenamiento. Si no la instalas, la planificación funciona igual con el resto de señales.

> 💡 **Atajo:** abre Claude en esta carpeta y pídele *«Ayúdame a instalar el conector de Garmin siguiendo la sección "Cómo conectar Garmin" del README»*. Te irá guiando paso a paso. Las claves y contraseñas escríbelas tú en la terminal, nunca en el chat.

### Opción A · Garmin Personal MCP (paso a paso)

**1. Instala `uv`**, la herramienta que descarga y ejecuta el conector. En Windows, abre PowerShell y ejecuta:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

En Mac o Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`. Después, cierra y vuelve a abrir la terminal.

**2. Crea tu clave de la API personal de Garmin:**
1. Entra en Garmin Connect desde el navegador.
2. Ve a [Ajustes → Personal API](https://connect.garmin.com/app/settings/personalApiToken).
3. Crea una clave y elige cuánto dura (de 30 días a un año). **Garmin solo la muestra una vez**: cópiala.

**3. Guarda la clave en tu ordenador:**

```powershell
uvx garmin-personal-mcp auth
```

Pega la clave cuando te la pida (no se ve al escribir, es normal). Para comprobar que funciona: `uvx garmin-personal-mcp auth --check`.

**4. Añade el conector a Claude.** En la app de Claude: **Ajustes → Desarrollador → Editar configuración**. Se abre el archivo `claude_desktop_config.json`. Déjalo así (si ya tenía otros conectores dentro de `mcpServers`, añade solo el bloque `garmin-personal`):

```json
{
  "mcpServers": {
    "garmin-personal": {
      "command": "uvx",
      "args": ["garmin-personal-mcp"]
    }
  }
}
```

**5. Cierra Claude del todo y vuelve a abrirlo.** En Windows, ciérralo también desde el icono de la bandeja del sistema.

**6. Pruébalo.** Pregúntale a Claude: *«¿Cómo he dormido esta noche según Garmin?»*. Si contesta con tus datos, ya está.

**Renovar la clave:** Garmin te avisa por email una semana antes de que caduque. Crea una nueva y repite el paso 3. No hace falta reiniciar nada.

### Opción B · Garmin MCP de Taxuspt (opcional)

Sigue las instrucciones de instalación y de inicio de sesión de [su README](https://github.com/Taxuspt/garmin_mcp). Al iniciar sesión se guarda un token en tu carpeta de usuario (`.garminconnect`), así que la contraseña no tiene que ir en el archivo de configuración.

Al añadirlo a `claude_desktop_config.json`, usa el perfil `minimal`. Así Claude solo carga las ~20 herramientas que hacen falta aquí (actividades, sueño, VFC, estrés, Body Battery y estado de entrenamiento) en lugar de más de 150:

```json
"garmin": {
  "command": "<ruta al ejecutable garmin-mcp que indica su README>",
  "args": [],
  "env": { "GARMIN_TOOL_PROFILE": "minimal" }
}
```

### Si algo falla

- **Claude no ve el conector:** revisa que el JSON no tenga comas de más o de menos (puedes pegarlo en el chat y pedir a Claude que lo revise) y reinicia la app del todo.
- **`uvx` no se reconoce:** cierra y abre la terminal después de instalar `uv`. Si sigue igual, reinicia el ordenador.
- **Error de autorización (opción A):** la clave ha caducado o se copió mal. Crea otra y repite el paso 3.
- **Si la tarea del domingo no puede leer Garmin,** planifica de forma conservadora y lo avisa en el título del resumen (`⚠️ sin datos de Garmin`). No se queda sin plan.

## Uso del día a día

- **Puntuar recetas:** en el evento del menú escribe «8 de 10» (o la nota que sea). Las de 7 o más pasan a favoritas; las de 5 o menos no vuelven a salir.
- **Carreras:** créalas en «Plan de Entrenamiento» con un título que empiece por `CARRERA` y pon km y desnivel en la descripción.
- **Cambios:** «el jueves no puedo», «tengo cena fuera el viernes», «me sobró lentejas»… díselo a Claude en el chat.
- **Planificar a mano:** si un domingo ya tienes la semana metida a mano en el calendario, la tarea la respeta y no la pisa. Solo toca los eventos que llevan la marca `[auto-plan …]`.

## Licencia

[MIT](LICENSE): puedes usarlo, copiarlo y adaptarlo libremente, citando el origen.
