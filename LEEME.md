# Camila Academic OS

Centro de control académico de Camila: panel del día, agenda y rutina, metas, 13 materias con temario completo, evaluaciones con registro de errores, repaso espaciado con exportación a Anki, profesores de IA en Claude, biblioteca de recursos y respaldo de datos.

Funciona en Windows y Android, sin servidor, sin suscripciones y sin claves de API. Todo es HTML, CSS y JavaScript sin dependencias.

## PUESTA EN MARCHA HOY + PRIMER DÍA (LUNES)

Sigue los pasos en orden. Todo es gratis. Tiempo total hoy: unos 40 minutos.

### Paso 0. Elige UNA forma principal de usar la app
- **Forma 1 (recomendada): la página de Claude.** Enlace: **https://claude.ai/artifact/XQhTjUjb8DJ1hyAS3JpDaT**. Se abre en la laptop y en el celular con la **misma cuenta de Claude** (la de William, dueña de la página) e intenta sincronizar los datos entre los dos. No hay que subir nada.
- **Forma 2: tu propia dirección en GitHub Pages.** Se instala como app y abre sin internet, y abre los PDF de exámenes UNT. Pero **cada equipo guarda sus propios datos** (se pasan con el respaldo). Elígela solo si la Forma 1 no te sincroniza bien.

Usa siempre la misma forma. Si usas las dos, tendrás dos progresos distintos.

### Paso 1. Laptop con Windows (10 min)
**Forma 1:**
1. Abre **Google Chrome** o **Microsoft Edge** y entra al enlace. Si pide iniciar sesión, entra con la cuenta de Claude.
2. Acceso directo: en **Chrome**, menú ⋮ → "Transmitir, guardar y compartir" → **"Crear acceso directo…"** → marca "Abrir como ventana" → Crear. En **Edge**, pulsa Ctrl+D y guárdala en la barra de favoritos.

**Forma 2 (GitHub Pages):**
1. Descarga **camila-os.zip** del proyecto → clic derecho → **Extraer todo**.
2. Crea una cuenta gratis en https://github.com y un repositorio nuevo llamado `camila-os` (Público).
3. En el repositorio: **Add file → Upload files** → arrastra **todo el contenido** de la carpeta extraída (index.html, manifest.webmanifest, sw.js, los iconos y la carpeta examenes-unt) → **Commit changes**.
4. **Settings → Pages →** "Deploy from a branch" → rama `main`, carpeta `/ (root)` → **Save**.
5. Espera 1 a 2 minutos y abre `https://TU-USUARIO.github.io/camila-os/`.
6. En Chrome o Edge, pulsa el icono **Instalar** de la barra de direcciones. Queda como una app más de Windows.

Tus datos nunca se suben a GitHub: solo la app vacía.

### Paso 2. Celular Android (5 min)
1. Abre **Chrome** y entra al mismo enlace (Forma 1, con la misma cuenta de Claude) o a tu dirección de GitHub Pages (Forma 2).
2. Menú ⋮ → **"Agregar a la pantalla principal"** (o "Instalar app") → Agregar.
3. Abre la app siempre desde ese icono.

### Paso 3. Prueba de sincronización (solo Forma 1, 2 min)
1. En la laptop, en el **Panel**, marca un hábito (por ejemplo "Higiene personal y baño").
2. En el celular, cierra la app y ábrela otra vez. El hábito debe aparecer marcado y abajo del menú debe decir "Sincronizado…".
3. Si no aparece, no te arriesgues: usa la laptop como equipo principal, el celular solo para consultar, y avísale a Claude en el proyecto.

### Paso 4. Ajustes de la app (5 min)
1. **Ajustes y respaldo:** revisa tu nombre.
2. **Agenda y rutina:** confirma si la semana que empieza el lunes es **A (limpieza)** o **B (platos)**. Si no coincide, pulsa "Cambiar semana A/B". La etapa inicial es **Adaptación** (31 h por semana); no la subas hasta que la app te lo sugiera.

### Paso 5. Profesores en Claude (10 min)
No necesitas configurar nada: el botón **Abrir clase** ya copia el prompt completo del profesor con tu avance. Solo instala **Claude** desde Google Play en el celular y entra con la misma cuenta.

Opcional, para tener cada profesor ordenado: en https://claude.ai → **Proyectos → Crear proyecto** → nómbralo, por ejemplo, "Profesor de Matemática" → en **Instrucciones** pega lo que copia el botón **"Copiar solo el prompt"** de ese profesor. Luego cada clase es un chat nuevo dentro de ese proyecto en el que pegas **"Copiar solo el estado"** (desde la página de la materia). El plan gratis permite pocos proyectos, así que crea solo los de las materias que usas cada día (Director y Matemática primero). Nunca mezcles dos profesores en el mismo proyecto o chat.

### Paso 6. Anki (10 min)
1. Laptop: descarga Anki desde https://apps.ankiweb.net/ . Celular: instala **AnkiDroid** desde Google Play.
2. Crea una cuenta gratis en https://ankiweb.net/ y entra con ella en los dos (botón **Sincronizar**).
3. Cuando tengas tarjetas: en la app, **Repaso y Anki → Descargar archivo para Anki (.txt)** → en Anki de la laptop: Archivo → Importar → Importar → Sincronizar. En el celular aparecen solas al sincronizar AnkiDroid.

### Paso 7. Google Calendar (opcional, 5 min)
1. En la app: **Agenda → Exportar a Google Calendar (.ics)**.
2. En https://calendar.google.com (en la laptop): ⚙ → Configuración → **Agregar calendario → Crear calendario** llamado "Camila OS".
3. ⚙ → Configuración → **Importar y exportar** → elige el archivo → en "Agregar al calendario" elige **Camila OS** → Importar.
4. Cuando cambies de etapa, borra el calendario "Camila OS" e impórtalo de nuevo.

### LUNES: primer día
1. Abre la app. El **Panel** te dice "Solo una cosa ahora" y el horario del día. Marca ✓ o ✗ en cada bloque cuando termine.
2. Primer bloque de estudio: **Profesores IA → Director académico → Abrir clase**. Pulsa "Abrir un chat nuevo de Claude" y pega (Ctrl+V en la laptop; en el celular mantén pulsado → Pegar). El director te hará la **prueba diagnóstica**.
3. Siguientes bloques: abre la materia del bloque → **Abrir clase con el profesor** → chat nuevo → pega. Guarda el enlace de cada chat en la tarjeta del profesor para volver con un clic.
4. **Cómo funciona una clase con los dos botones:**
   - **Abrir clase:** copia el prompt del profesor + tu avance, tus errores y el siguiente tema **solo de esa materia**.
   - Estudias con el profesor. Al terminar escribes **CIERRE** y él te da un "INFORME DE SESIÓN".
   - **Pegar informe:** copias ese informe completo, lo pegas en la app, revisas la lista "Esto se va a actualizar" y pulsas **Aplicar**. Se actualizan temas, notas, errores, repasos y la tarea de mañana.
   - Si abres una clase y no pegas el informe, el Panel muestra el aviso **"Clase sin informe"** hasta que lo pegues o pulses "No hubo clase".
   - Un tema solo pasa a **Dominado** con dos evaluaciones de 85% o más sin ayuda, separadas por 3 días o más. La app nunca lo marca Dominado solo por lo que diga el informe.

### Cada domingo (15 min)
1. **Ajustes y respaldo → Descargar respaldo (.json)** y súbelo a Google Drive (carpeta `CamilaOS/respaldos`).
2. **Profesores IA → Copiar informe general para el Director** y pégalo en el chat del director para planear la semana.
3. Sincroniza Anki.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa (con "Abrir clase" y "Pegar informe" para los profesores de Claude) (incluye los 85 recursos de la biblioteca y los 13 prompts de profesores con su protocolo). |
| `manifest.webmanifest` | Permite instalarla como app en Android y Windows. |
| `sw.js` | Guarda la app para que abra sin internet (cuando está publicada en https). |
| `icon-192.png`, `icon-512.png` | Iconos de la app. |
| `examenes-unt/` | 14 solucionarios del examen de admisión UNT Área B (2020-II a 2027-I) en PDF. La biblioteca los abre directamente desde la carpeta. |
| `LEEME.md` | Este documento. |

## Cómo usarla

Hay tres formas. Los datos se guardan **en el navegador de cada lugar**, así que elige una como principal.

### A. En Windows, sin instalar nada (la más simple)
1. Descarga la carpeta completa y descomprímela, por ejemplo en `Documentos\CamilaOS`.
2. Haz doble clic en `index.html`. Se abre en Edge o Chrome.
3. Crea un acceso directo en el escritorio (clic derecho en `index.html` → Enviar a → Escritorio).
4. Usa siempre el mismo navegador: los datos quedan guardados en él.

### B. En Windows y Android con la misma dirección web (recomendada)
Publica la carpeta gratis en GitHub Pages:
1. Crea una cuenta gratuita en github.com.
2. Crea un repositorio nuevo llamado `camila-os` (público).
3. Pulsa "Add file → Upload files" y sube los archivos de la app y la carpeta `examenes-unt` (puedes arrastrar la carpeta completa).
4. Ve a Settings → Pages → "Deploy from a branch" → rama `main` → carpeta `/ (root)` → Save.
5. En un minuto tendrás una dirección como `https://TU-USUARIO.github.io/camila-os/`.
6. **Android:** abre esa dirección en Chrome → menú ⋮ → "Instalar app" o "Agregar a pantalla principal".
7. **Windows:** abre la dirección en Edge o Chrome → icono "Instalar" en la barra de direcciones.

Una vez instalada abre sin internet. Cada dispositivo guarda sus propios datos: pásalos con el respaldo (ver abajo). Tus datos nunca se suben a GitHub; solo se sube la app vacía.

### C. Dentro de Claude
La versión publicada en Claude abre en la PC y en el celular con tu cuenta de Claude. Intenta sincronizar tus datos con tu cuenta (el estado aparece abajo del menú lateral). La lógica de sincronización se probó con un almacenamiento simulado (un dispositivo nuevo recibe los datos sin borrarlos), pero todavía no entre dos dispositivos reales: la primera vez, marca algo en la PC y confirma que aparece en el celular antes de confiar en ella. Sigue haciendo respaldos.

## Respaldo (no pierdas tu progreso)
- **Ajustes y respaldo → Descargar respaldo (.json).** Hazlo cada domingo en la revisión semanal.
- Guarda el archivo en Google Drive (carpeta `CamilaOS/respaldos`).
- Para pasar datos al otro dispositivo: descarga el respaldo de Drive y usa **Restaurar respaldo**. Esto reemplaza los datos de ese dispositivo.
- Si borras los datos del navegador, también se borra el progreso: por eso el respaldo semanal.

## Qué hace cada módulo

- **Panel:** saludo y fecha, "Solo una cosa ahora" (la siguiente acción más importante), temporizador de enfoque de 5/15/25/50 minutos, tareas de hoy y atrasadas, horario del día, hábitos, próximas evaluaciones, minutos de estudio de la semana, metas principales y progreso por materia.
- **Agenda y rutina:** régimen de estudio intensivo en 3 etapas (Adaptación 31 h/semana, Intensificación 40 h, Consolidación 43 h), cada una con su versión de Semana A (limpieza) y Semana B (platos), que se alternan solas cada lunes. La tarjeta "Régimen de estudio intensivo" muestra la etapa, las semanas que llevas y si ya cumples los criterios para subir. Matemática va primero cada mañana y su materia avanza sola (Matemática básica → Aritmética → Álgebra → Geometría → Trigonometría). Se mantienen el sueño de 22:30 a 6:00, las comidas, los turnos exactos de Thor, la limpieza (sábado 15:10 a 16:40 en semana A), los platos (semana B) y el gimnasio lunes, miércoles y viernes de 17:45 a 19:55 con ida, vuelta y baño. Incluye calendario semanal visual, revisión de choques, calendario mensual, horas por materia, registro de sesiones, hábitos y plantilla editable. **Exportar a Google Calendar (.ics)** exporta la etapa actual.
- **Cumplimiento:** cada bloque de hoy tiene ✓ (hecho) y ✗ (no cumplido). Al marcar ✓ un bloque de estudio se abre el registro de la sesión: objetivo, qué estudié, qué comprendí y qué necesito reforzar (puede marcar el tema como "Necesita refuerzo"). El botón ▶ abre el temporizador con el objetivo del bloque.
- **Pendientes sin acumular:** un bloque de estudio no cumplido pasa al siguiente **bloque comodín** libre (martes, jueves y sábado por la tarde), uno por bloque. Si no hay espacio en las próximas 2 semanas, queda "en espera" para que decidas descartarlo o juntarlo: nunca se agrega estudio en horas de descanso o sueño.
- **Plan del día:** propone un objetivo concreto para cada bloque según el siguiente tema de cada materia; puedes editarlo.
- **Metas:** diarias, semanales, mensuales, trimestrales, anuales y de largo plazo, con descripción, fechas, prioridad, estado, actividades (el % se calcula solo) y evidencias.
- **Materias:** 13 materias, 247 temas en unidades con subtemas, dificultad, estado, último y próximo repaso, apuntes y registro de errores. **Un tema solo puede marcarse "Dominado" si aprueba dos evaluaciones** con 85% o más, separadas por al menos 3 días (la misma regla que usan los profesores de Claude; la nota se cambia en Ajustes).
- **Evaluaciones:** prácticas, exámenes y simulacros, programados o con nota; errores ligados a temas; gráfico de evolución, promedio por materia, tendencia y lista de "Qué estudiar después". Reglas al registrar una nota: 85% o más → primera aprobación (En práctica, confirmar en 3 días) y, si ya había una aprobación de hace 3 días o más, Dominado con repaso programado; 60–84% → En práctica; menos de 60% → Necesita refuerzo.
- **Repaso y Anki:** temas que toca repasar hoy (intervalos 1, 3, 7, 14, 30, 60 días), creador de tarjetas por mazo (fórmulas, vocabulario, conceptos, física, química, definiciones, tecnología), carga masiva, práctica rápida y exportación a Anki.
- **Profesores IA:** "Abrir clase" copia el prompt del profesor con tu avance, errores y siguiente tema de esa materia; "Pegar informe" lee el Informe de sesión del profesor y actualiza la app (sin API ni pagos). Los 13 profesores tienen sus prompts ya cargados (botón "Copiar prompt") y el protocolo de comunicación entre ellos; cada uno con su prompt, el enlace a su chat de Claude y su último informe. "Copiar estado de la materia" y "Copiar informe general para el Director" generan el texto para pegar en Claude. "Importar prompts (JSON)" carga todos los prompts de una vez.
- **Biblioteca:** 85 recursos investigados (incluye 14 solucionarios UNT en PDF que abren desde la carpeta de la app; en la versión dentro de Claude no abren, ahí usa la copia descargada o sube los PDF a tu Drive y edita el enlace) por materia, nivel y tema (incluye admisión UNI, UNMSM y UNT), con búsqueda y filtros. Se pueden agregar, editar e importar más.

## Anki (gratis en Windows y Android)
1. Instala Anki para Windows desde https://apps.ankiweb.net/ y AnkiDroid desde Google Play.
2. Crea una cuenta gratuita en https://ankiweb.net/.
3. En la app: **Repaso y Anki → Descargar archivo para Anki (.txt)**.
4. En Anki de Windows: Archivo → Importar → elige el archivo. Usa el tipo de nota "Básico". El archivo trae encabezados que indican tabulación como separador, el mazo en la columna 3 y las etiquetas en la columna 4 (requiere Anki 2.1.54 o superior). Los mazos con `::` se crean como submazos.
5. Pulsa Sincronizar en Anki de Windows y luego en AnkiDroid con la misma cuenta.

## Qué hace la app y qué se delega
| Función | Dónde |
|---|---|
| Metas, temario, estados, evaluaciones, errores, horario, hábitos, enfoque | Esta app |
| Memoria a largo plazo con algoritmo de repaso | Anki + AnkiDroid (la app crea y exporta las tarjetas) |
| Clases y explicaciones | Profesores en Claude |
| Recordatorios en el celular | Google Calendar (importando el .ics) |
| Respaldo en la nube | Google Drive (archivo .json) |
| Práctica guiada y videos | Khan Academy, YouTube y la biblioteca |
| Gráficas y geometría | GeoGebra y Desmos (enlaces en la biblioteca) |

Notion no hace falta: duplicaría lo que ya hace esta app.

## Mantenimiento
- **Actualizar la app:** reemplaza `index.html` por la versión nueva (en GitHub: sube el archivo encima del anterior). Tus datos no se borran porque viven en el navegador, pero haz un respaldo antes.
- **Ampliar el temario:** el temario está en la lista `SYL` dentro de `index.html`. Para no perder progreso, agrega temas al final de cada unidad.
- **Reiniciar:** Ajustes → Reiniciar datos (pide escribir REINICIAR).

## Fases del proyecto
| Fase | Estado |
|---|---|
| 1. Arquitectura y planificación | Hecha: app web local, sin servidor, datos en el navegador, respaldo JSON, sincronización opcional |
| 2. Diseño visual y experiencia | Hecha: identidad verde azulado + coral, menú lateral en PC, barra inferior en celular, modo claro y oscuro |
| 3. Centro de operaciones | Hecha: Panel |
| 4. Módulos académicos | Hecha: Materias, Metas, Agenda y rutina |
| 5. Seguimiento y evaluaciones | Hecha: Evaluaciones, Repaso, estadísticas |
| 6. Profesores de IA | Hecha: 13 prompts y protocolo cargados |
| 7. Biblioteca | Hecha: 85 recursos cargados, con solucionarios UNT incluidos |
| 8. Pruebas | Probado en Chrome de escritorio y en tamaño de celular: navegación, regla de "Dominado" (dos aprobaciones), evaluaciones, temporizador, exportación Anki y .ics, respaldo y restauración, instalación y modo sin internet |
| 11. Régimen intensivo por etapas | Hecha: 3 etapas × semanas A y B, sin choques en las 6 versiones |
| 10. Horario real (actualización) | Hecha: Semana A y B, turnos de Thor, cumplimiento, registro de sesiones, reorganización de pendientes y estadísticas semanales. Sin choques comprobado por la app |
| 9. Puesta en marcha | Sigue la opción A, B o C de arriba |
