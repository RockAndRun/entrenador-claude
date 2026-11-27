# 03 · MÓDULO AUTOMATIZACIÓN SEMANAL

> Procedimiento de la tarea programada de **cada domingo a las 17:00** (Europe/Madrid).
> Se ejecuta sin nadie delante: **no hagas preguntas**. Decide con la información disponible y deja escrito qué has supuesto y por qué.
> Se usa junto con `01_PERFIL_Y_REGLAS.md`. Si hay conflicto, manda la §1 (Filosofía) del perfil.

---

## Definiciones
- **Hoy:** el domingo de la ejecución.
- **Semana planificada:** del lunes siguiente al domingo siguiente (7 días).
- **Ventana de menús:** de la cena del lunes siguiente a la comida del lunes posterior.
- **Marca de la automatización:** todo evento que crees lleva en la última línea de la descripción:
  `[auto-plan AAAA-Www]` (semana ISO de la semana planificada; por ejemplo, `[auto-plan 2026-W46]`).
  **Solo puedes modificar o borrar eventos que lleven esta marca.** Nunca toques eventos sin marca: son míos (carreras, planes manuales, compromisos).

---

## Paso 0 · Comprobaciones de seguridad (antes de nada)
1. **Fecha de inicio:** si hoy es anterior al **domingo <FECHA DE ARRANQUE>**, no hagas nada y termina.
2. **Semana ya planificada a mano:** si en «Plan de Entrenamiento» la semana planificada ya tiene eventos de entrenamiento **sin** la marca `[auto-plan …]` (y que no sean `CARRERA`), **no planifiques entrenos ni menús**. Crea solo el evento `📋 Resumen semana …` avisando de que la semana ya estaba planificada a mano, y termina.
3. **Menús ya planificados a mano:** aplica lo mismo en «Menús» para la ventana de menús. Si ya hay menús sin marca, no crees menús, batch cooking ni lista de la compra; planifica solo los entrenos y avísalo en el resumen.

## Paso 1 · Leer contexto
1. Lee `01_PERFIL_Y_REGLAS.md` completo.
2. Lee las últimas 4 entradas de `04_REGISTRO_SEMANAL.md` (continuidad entre semanas).
3. Si existe `peso.csv`, lee las últimas filas.
4. Lee `compra/tapers.md` (tápers en casa).

## Paso 2 · Leer lo que ha pasado (Garmin)
Para los **últimos 14 días** (con más peso los últimos 7):
- Actividades: tipo, distancia, duración, FC media, desnivel, parciales de las sesiones de calidad.
- VFC (HRV): estado y media semanal frente a su línea base.
- Sueño, FC en reposo, Body Battery y estrés.
- Estado de entrenamiento: carga aguda/crónica, ratio, balance, VO2max.
- Zonas de FC actuales.

Compara lo **planificado** (eventos con marca de la semana pasada en «Plan de Entrenamiento») con lo **hecho**. Las sesiones no hechas no se recuperan.

## Paso 3 · Leer lo que viene (Google Calendar)
- **Plan de Entrenamiento:** eventos cuyo título empiece por `CARRERA` en las **próximas 16 semanas** (lee la descripción: km, desnivel, notas).
- **VACACIONES:** días de vacaciones en la semana planificada.
- **Compromisos fijos** (los calendarios de solo lectura de la §8 del perfil, por ejemplo partidos o actividades de los hijos): en la semana planificada y en la ventana de menús, aplica lo que diga la §4 del perfil para esos días. Menciónalo en el resumen.
- **Calendario personal** (el indicado en la §8 del perfil): compromisos en la semana planificada que choquen con los horarios de entreno o de comidas (cenas fuera, viajes, partidos…).
- **Recetas favoritas:** lee `05_RECETAS_FAVORITAS.md` de esta carpeta (lista base, con observaciones que hay que respetar).
- **Menús:** recetas puntuadas («X de 10») en los últimos 18 meses, buscando por texto «de 10». Lee todas las páginas de resultados. Si una receta 🆕 tiene 7 o más y no está en `05_RECETAS_FAVORITAS.md`, añádela al final de su sección (desayuno, comida o cena) con su nota, y menciónalo en el resumen. Si tiene 5 o menos, no la vuelvas a proponer.

## Paso 4 · Decidir la semana
1. Fase actual según la fecha y las fases del perfil (§6).
2. Ajuste por **fatiga** (señales de la §6 del perfil).
3. Ajuste por **carreras** próximas o recién corridas (§6).
4. Ajuste por **vacaciones y compromisos**.
5. Si la semana pasada se hizo menos de lo planificado, no subas la carga; mantenla o bájala.
6. Ninguna decisión puede contradecir la §1 del perfil.

## Paso 5 · Escribir el plan de entrenamiento
Calendario **«Plan de Entrenamiento»**, una entrada por día de la semana planificada:
- **Título:** emoji + tipo de sesión, en corto (por ejemplo, `🏃‍♂️ Series 5×1000 a ritmo umbral`).
- **Hora:** según el perfil (§4). Duración realista del evento.
- **Descripción, paso a paso:**
  - Carrera: calentamiento, bloques (repeticiones, duración o distancia, zona de FC **y** ritmo orientativo), recuperaciones, vuelta a la calma, terreno recomendado.
  - Fuerza: calentamiento, ejercicios con series × repeticiones o tiempo, descanso, material y una indicación técnica clave por ejercicio.
  - Gravel: duración, zona y terreno.
  - Descanso: 🛌 evento de día completo.
  - Una línea final de por qué de la sesión (cómo encaja en la semana).
- Los días con un evento `CARRERA` no crees ninguna sesión: la carrera ya es la sesión. No modifiques el evento de la carrera.

**Antes de crear:** busca en la semana planificada eventos con la marca de esa semana. Si existen (una ejecución anterior falló o se repitió), **actualízalos o bórralos y créalos de nuevo**. Así nunca habrá duplicados.

## Paso 6 · Escribir los menús
Calendario **«Menús»**, ventana de la cena del lunes a la comida del lunes siguiente:
- Un evento por comida con su hora del perfil (§7). Título: emoji + comida + plato (por ejemplo, `🍽️ COMIDA: Garbanzos con espinacas y bacalao`).
- Descripción: ingredientes y elaboración breve. Para las recetas favoritas, mantén el nombre igual que en el calendario para que se puedan seguir puntuando.
- Los días de entreno, la comida de recuperación.
- Ajusta la carga energética a la semana: más hidratos el día antes y el día de la tirada larga o de una carrera.
- Aproximadamente 2/3 de los platos de favoritas (8–10 a menudo, 7 de vez en cuando, ≤ 5 nunca), respetando las observaciones de `05_RECETAS_FAVORITAS.md` (máximos por semana, tipo de día, temporada). Evita repetir el mismo plato que la semana anterior.
- El resto, 1–3 recetas nuevas con `🆕` en el título, para que las pueda puntuar.
- **Tápers** (`compra/tapers.md`):
  1. Primero, mueve a «Consumidos» los tápers ya asignados a una comida que ha pasado.
  2. Coloca cada táper pendiente en una comida o cena **antes de su fecha «Consumir antes de»**, empezando por el que caduca antes (los de nevera mandan sobre los de congelador). Si alguno caduca antes del lunes, no lo asignes y avísalo en el resumen.
     Los de fecha desconocida («lo antes posible») van antes que los de fecha conocida. Ritmo: **2–3 tápers por semana**, sin poner dos platos de cuchara con legumbre el mismo día y respetando los máximos de legumbre del perfil. El cordero y los platos de cuchara pesados (cocido, potaje) mejor en comida que en cena.
  3. Cada táper sustituye a un plato del plan (no cuenta para el 2/3 de favoritas). Título: `🥡 TÁPER: <plato>`. Descripción: de dónde viene, cómo calentarlo y, si viene del congelador, cuándo pasarlo a la nevera (la noche anterior).
  4. No incluyas en la lista de la compra ni en el batch cooking nada de lo que habría llevado el plato sustituido.
  5. Rellena «Asignado a» en `compra/tapers.md`. Si no se puede escribir, dilo en el resumen.

Calendario **«Batch Cooking»**:
- Evento lunes ~19:30 «🍳 Batch cooking»: qué se prepara, en qué orden y para qué comidas sirve.
- Evento lunes 17:00 «🛒 Lista de la compra»: ingredientes agrupados por sección del súper (frutería, carnicería/pescadería, lácteos, despensa, congelados), con cantidades y en formato checklist (`☐ …`). Descuenta lo básico de despensa.

Aplica la misma regla de marca y de no duplicar del Paso 5.

## Paso 7 · Resumen y registro
1. Crea en **«Plan de Entrenamiento»** un evento de día completo el **lunes** titulado `📋 Resumen semana AAAA-Www`, con:
   - 2–3 líneas de cómo fue la semana pasada (hecho frente a planificado, datos clave).
   - Estrategia de esta semana y por qué.
   - **Supuestos** que has hecho y **avisos** (fatiga, carrera cercana, datos que no se han podido leer).
   - Una frase motivadora basada en un dato real, no genérica.
2. Añade al final de `04_REGISTRO_SEMANAL.md` una entrada con el mismo contenido en formato breve (fecha, fase, km, carga, decisiones, supuestos). Si no se puede escribir el archivo, dilo en el resumen.

## Si algo falla
- **Garmin no responde:** planifica de forma conservadora con lo que haya en el calendario y el registro, y avísalo en el título del resumen (`📋 Resumen semana … ⚠️ sin datos de Garmin`).
- **No hay acceso a la carpeta:** usa lo que hay en el calendario y avísalo en el resumen.
- **No se puede escribir en un calendario:** termina lo que sí puedas y explica qué ha quedado pendiente en el resumen.
- **Nunca** borres un evento sin marca, ni para «ordenar».
