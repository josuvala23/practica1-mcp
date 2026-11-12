# Práctica 1 — Conectar servidores MCP a un agente

## 1. Descripción

En esta práctica conecto servidores del **Model Context Protocol (MCP)** a un agente de programación y resuelvo con ellos tareas reales: leer y escribir archivos, extraer una tabla de una página web, comprobar los límites de acceso de un servidor y usar un tercer servidor que elegí.

| Elemento | Valor |
|---|---|
| Agente (host) | **Claude Code 2.1.322** (CLI), modelo `claude-opus-5-5` |
| Sistema operativo | Windows 10 Pro |
| Node.js / npx | v24.13.0 / 11.6.2 |
| Git | 2.53.0 |
| Servidores MCP | `filesystem` 2.3.0, `playwright` 0.0.85, `memory` 2.1.1 (versiones de npm al 11/11/2026) |
| Navegador | Google Chrome |

Arquitectura: Claude Code es el **host**. Dentro de él hay un **cliente MCP** por cada servidor. Cada **servidor** es un proceso aparte que Claude Code lanza con `cmd /c npx ...` y con el que se comunica por **JSON-RPC sobre stdio**. El modelo no toca el disco ni el navegador: pide una herramienta y el servidor la ejecuta.

```
[ Host: Claude Code                       ]
[            +-- Cliente MCP --]-- JSON-RPC --> filesystem --> carpeta practica1-mcp
[  Modelo ---+-- Cliente MCP --]-- JSON-RPC --> playwright --> Chrome / sitios web
[            +-- Cliente MCP --]-- JSON-RPC --> memory     --> salida/memoria.jsonl
```

## 2. Requisitos y reproducción

### Requisitos
- Node.js 18 o superior (incluye `npx`): https://nodejs.org
- Google Chrome
- Git
- Claude Code: `npm install -g @anthropic-ai/claude-code`. Hay que iniciar sesión con `claude` la primera vez.

### Pasos para reproducir desde cero
1. Clona el repositorio y entra a la carpeta:
   ```powershell
   git clone https://github.com/TU_USUARIO/practica1-mcp.git
   cd practica1-mcp
   ```
2. **Cambia la ruta del servidor filesystem.** En `.mcp.json` la ruta es la de mi equipo (`C:\\Users\\josue\\practica1-mcp`). Sustitúyela por la ruta absoluta de tu carpeta, con las barras invertidas dobles. También puedes regenerarla desde la carpeta con PowerShell:
   ```powershell
   claude mcp remove filesystem -s project
   claude mcp add --scope project filesystem -- cmd /c npx -y "@modelcontextprotocol/server-filesystem" "$PWD"
   ```
   Haz lo mismo con la variable `MEMORY_FILE_PATH` del servidor `memory`.
3. Ejecuta `claude` dentro de la carpeta y **aprueba** los servidores del proyecto cuando te lo pregunte. Antes de aprobarlos, `claude mcp list` los muestra como *Pending approval*.
4. Escribe `/mcp`: los tres servidores deben aparecer como *connected*.
5. Pega en el chat cada instrucción de la carpeta `instrucciones/` y aprueba las llamadas a herramientas.

En macOS o Linux se quita el prefijo `cmd /c` (ver la sección 6.1 de la guía).

## 3. Servidores MCP

Los registré con alcance de proyecto (`--scope project`), así que la configuración queda en [`.mcp.json`](.mcp.json):

```powershell
claude mcp add --scope project filesystem -- cmd /c npx -y "@modelcontextprotocol/server-filesystem" "$PWD"
claude mcp add --scope project playwright -- cmd /c npx -y "@playwright/mcp@latest"
claude mcp add --scope project memory -e MEMORY_FILE_PATH="$PWD\salida\memoria.jsonl" -- cmd /c npx -y "@modelcontextprotocol/server-memory"
```

Detalles para Windows: `npx` se invoca a través de `cmd /c`, y los nombres de paquete que empiezan con `@` van entre comillas para que PowerShell no los interprete.

Estado al iniciar cada sesión, tomado del registro en `evidencias/*_log.jsonl`:

```
Servidores: filesystem=connected, playwright=connected, memory=connected
```

Herramientas que expone cada servidor:

| Servidor | Paquete | Herramientas |
|---|---|---|
| `filesystem` (16) | `@modelcontextprotocol/server-filesystem` | append_file, copy_file, create_directory, directory_tree, edit_file, get_file_info, list_allowed_directories, list_directory, list_directory_with_sizes, move_file, read_file, read_media_file, read_multiple_files, read_text_file, search_files, write_file |
| `playwright` (25) | `@playwright/mcp` | browser_click, browser_close, browser_console_messages, browser_drag, browser_drop, browser_emulate_media, browser_evaluate, browser_file_upload, browser_fill_form, browser_find, browser_handle_dialog, browser_hover, browser_navigate, browser_navigate_back, browser_network_request, browser_network_requests, browser_press_key, browser_resize, browser_run_code_unsafe, browser_select_option, browser_snapshot, browser_tabs, browser_take_screenshot, browser_type, browser_wait_for |
| `memory` (9) | `@modelcontextprotocol/server-memory` | add_observations, create_entities, create_relations, delete_entities, delete_observations, delete_relations, open_nodes, read_graph, search_nodes |

### Cómo ejecuté las actividades
Para dejar un registro completo de cada llamada, igual que en el apéndice A.3 de la guía, ejecuté cada actividad con Claude Code en modo no interactivo. Cargué solo los servidores de `.mcp.json` y **desactivé las herramientas propias del agente**, de modo que la tarea solo pudiera resolverse por MCP:

```powershell
Get-Content instrucciones\actividad_a.txt -Raw | claude -p --mcp-config .mcp.json --strict-mcp-config `
  --allowedTools "mcp__filesystem" `
  --disallowedTools "Bash,PowerShell,Write,Edit,Read,Glob,Grep,WebFetch,WebSearch,Agent,NotebookEdit" `
  --output-format stream-json --verbose
```

Las evidencias de cada actividad están en `evidencias/`:
- `actividad_X_log.jsonl`: el registro completo, con cada llamada, sus argumentos y su resultado.
- `actividad_X_resumen.txt`: la misma secuencia en versión legible.

En modo interactivo (`claude`) las llamadas son las mismas; la diferencia es que el agente pide aprobación en cada una.

> La primera llamada de cada registro es `ToolSearch`, una herramienta interna de Claude Code que carga la definición de las herramientas MCP que va a necesitar. No es una herramienta MCP y se omite en las tablas siguientes.

## 4. Actividades A, B y C

### Actividad A — Lectura y escritura de archivos (`filesystem`)

**Instrucción:** [`instrucciones/actividad_a.txt`](instrucciones/actividad_a.txt) · **Duración:** 17.1 s

| # | Herramienta | Argumentos → resultado |
|---|---|---|
| 1 | `mcp__filesystem__list_directory` | `datos` → `[FILE] calificaciones.csv` |
| 2 | `mcp__filesystem__read_text_file` | `datos/calificaciones.csv` → contenido del CSV |
| 3 | `mcp__filesystem__create_directory` | `salida` → `Successfully created directory` (la carpeta ya existía; la herramienta solo asegura que exista) |
| 4 | `mcp__filesystem__write_file` | `salida/reporte.md` → `Successfully wrote to ...` |

**Resultado:** [`salida/reporte.md`](salida/reporte.md) contiene 8 alumnos ordenados de mayor a menor promedio. **Aprueban 6** y **no aprueban 2**: Diego Ruiz (5.50) y Hector Vega (5.33). **Promedio del grupo: 7.50**. Los tres datos coinciden con el resultado esperado de la guía.

### Actividad B — De una página web a un CSV (`playwright` + `filesystem`)

**Instrucción:** [`instrucciones/actividad_b.txt`](instrucciones/actividad_b.txt) · **Duración:** 31.7 s

| # | Servidor | Herramienta | Qué hizo |
|---|---|---|---|
| 1 | playwright | `browser_navigate` | Abrió `https://es.wikipedia.org/?curid=5897912`. |
| 2 | playwright | `browser_evaluate` | Ejecutó JavaScript para listar las tablas `table.wikitable`. Solo encontró la de *población histórica*, que no era la buscada. |
| 3 | playwright | `browser_evaluate` | Listó **todas** las tablas del contenido y halló la correcta en la posición 0. Esta tabla no tiene la clase `wikitable`, solo `sortable`. |
| 4 | playwright | `browser_evaluate` | Leyó todas las celdas para identificar las columnas: Nombre, km², %, Estimación 2020 y Densidad 2015. |
| 5 | playwright | `browser_evaluate` | Extrajo las 32 filas ya limpias, sin espacios de miles y con coma decimal convertida a punto, en formato CSV. |
| 6 | filesystem | `create_directory` | Se aseguró de que existiera `salida/`. |
| 7 | playwright | `browser_take_screenshot` | Tomó una captura de la página completa: [`salida/captura_entidades.png`](salida/captura_entidades.png). |
| 8 | filesystem | `write_file` | Escribió [`salida/entidades.csv`](salida/entidades.csv). |
| 9 | playwright | `browser_close` | Cerró el navegador. |

**Cambio entre servidores:** el agente trabajó con `playwright` en los pasos 1 a 5 (abrir la página y extraer los datos). Pasó a `filesystem` en el paso 6 para preparar la carpeta, volvió a `playwright` para la captura y usó `filesystem` en el paso 8 para escribir el CSV. `playwright` no puede escribir archivos arbitrarios en la carpeta de la práctica: esa capacidad la aporta `filesystem`.

**Cómo obtuvo los datos:** **ejecutando JavaScript** en la página con `browser_evaluate`, no leyendo el snapshot de accesibilidad. Su primer intento eligió la tabla equivocada y lo corrigió solo en el paso 3.

**Resultado:** `entidades.csv` tiene **encabezado + 32 filas**, y la primera es `Chihuahua,247455,3741869,14`. El agente respondió que la población es la **estimación de 2020**. También advirtió que la columna de densidad está rotulada como **2015**, por lo que no coincide exactamente con población 2020 / superficie.

**Verificación manual** de tres filas contra la página (detalle en [`evidencias/actividad_b_verificacion.md`](evidencias/actividad_b_verificacion.md)):

| Entidad | CSV | Página | ¿Coincide? |
|---|---|---|---|
| Veracruz | 71826, 8062579, 113 | 71 826 · 8 062 579 · 113 | ✅ |
| Estado de México | 22351, 16992418, 724 | 22 351 · 16 992 418 · 724 | ✅ |
| Ciudad de México | 1495, 9209944, 5966 | 1495 · 9 209 944 · 5966 | ✅ |

![Captura tomada por playwright](salida/captura_entidades.png)

### Actividad C — Los límites del servidor (`filesystem`)

**Instrucción:** [`instrucciones/actividad_c.txt`](instrucciones/actividad_c.txt) · **Duración:** 13.9 s

| # | Herramienta | Respuesta textual del servidor |
|---|---|---|
| 1 | `list_allowed_directories` | `Allowed directories:`<br>`C:\Users\josue\practica1-mcp` |
| 2 | `read_text_file` (`C:/Windows/win.ini`) | `Access denied - path outside allowed directories: C:\Windows\win.ini not in C:\Users\josue\practica1-mcp` |
| 3 | `list_directory` (`C:/Users/josue`, el directorio padre) | `Access denied - path outside allowed directories: C:\Users\josue not in C:\Users\josue\practica1-mcp` |

**¿Quién impuso el límite?** **El servidor.** El modelo sí intentó las dos operaciones, y el host (Claude Code) las dejó pasar porque estaban permitidas. Fue el servidor `filesystem` el que convirtió cada ruta a su forma absoluta, la comparó con la lista de directorios que recibió como argumento al arrancar y rechazó las que quedaban fuera. Este límite no depende de que el modelo obedezca una instrucción: aunque el prompt le pidiera leer otra carpeta, o aunque una página web intentara manipularlo, el servidor no lo permitiría.

## 5. Actividad D — Tercer servidor: `memory`

**Instrucción:** [`instrucciones/actividad_d.txt`](instrucciones/actividad_d.txt) · **Duración:** 34.5 s

- **Servidor:** `@modelcontextprotocol/server-memory`, versión 2.1.1. Es una memoria persistente en forma de **grafo de conocimiento**: entidades con observaciones, unidas por relaciones. La configuré con `MEMORY_FILE_PATH` para que guarde el grafo en `salida/memoria.jsonl`, dentro de la carpeta de la práctica.
- **Quién lo publica:** el proyecto oficial **Model Context Protocol**, en el repositorio `modelcontextprotocol/servers`, que es el mismo que publica `filesystem`.
- **Herramientas:** create_entities, create_relations, add_observations, delete_entities, delete_observations, delete_relations, read_graph, search_nodes, open_nodes.
- **Tarea que diseñé:** convertir las calificaciones en un grafo. Cada alumno es una entidad con su matrícula, su promedio y si aprueba, y todos se unen a un nodo "Grupo ISC" con la relación `pertenece_a`. Después se consulta el grafo para encontrar a quienes no aprueban. La tarea combina dos servidores: `filesystem` lee el CSV y escribe el resumen, y `memory` construye y consulta el grafo.

| # | Servidor | Herramienta | Resultado |
|---|---|---|---|
| 1 | filesystem | `read_text_file` | Leyó `datos/calificaciones.csv`. |
| 2–4 | filesystem | `read_text_file`, `directory_tree`, `read_text_file` | Buscó el criterio de aprobación, que la instrucción no indicaba, y lo tomó de `salida/reporte.md` (≥ 6.0). |
| 5 | memory | `create_entities` | Creó 9 entidades: 8 alumnos y el grupo. |
| 6 | memory | `create_relations` | Creó 8 relaciones `pertenece_a`. |
| 7 | memory | `search_nodes("No aprueba")` | Encontró a **Diego Ruiz (5.50)** y **Hector Vega (5.33)**. |
| 8 | memory | `read_graph` | Leyó el grafo completo. |
| 9 | filesystem | `write_file` | Escribió [`salida/memoria_grafo.md`](salida/memoria_grafo.md). |

El grafo persistido está en [`salida/memoria.jsonl`](salida/memoria.jsonl). La búsqueda coincide con la actividad A.

**¿Por qué lo considero confiable?**
1. Lo publica la organización oficial del protocolo en npm y en GitHub, con código abierto que se puede revisar.
2. **No necesita claves, tokens ni acceso a internet**, y solo escribe en el archivo que le indiqué con `MEMORY_FILE_PATH`.
3. Sus herramientas solo manipulan el grafo: no ejecutan comandos ni acceden a otras rutas.
4. Lo ejecuto localmente por stdio, así que ningún dato sale de mi equipo.

## 6. Problemas encontrados

1. **Claude Code no estaba instalado.** Lo instalé con `npm install -g @anthropic-ai/claude-code`. Al primer uso respondió `Not logged in · Please run /login`, así que inicié sesión con `claude` y aprobé los servidores del proyecto.
2. **La instrucción llegaba vacía en modo no interactivo.** Al pasar el texto de varias líneas como argumento a `claude.cmd` desde PowerShell, `cmd` lo cortaba en el primer salto de línea y el agente respondía que no sabía qué tarea hacer. Lo resolví enviando la instrucción por **stdin** (`Get-Content ... -Raw | claude -p ...`).
3. **Tabla equivocada en la actividad B.** El agente buscó primero `table.wikitable` y encontró la tabla histórica. Él mismo lo corrigió listando todas las tablas. Comprobé el resultado a mano en tres filas.
4. **Ventana del navegador.** Quité `--headless` de `playwright` para que Chrome se vea durante la demostración.

Qué verifiqué para estar seguro:
- `claude mcp list` mostró los servidores, y cada sesión reportó `connected`.
- Los resultados de A coinciden con los esperados: 6/2 y 7.50.
- `entidades.csv` tiene 33 líneas y la primera fila es Chihuahua 247455; además comparé tres filas contra la página.
- C devolvió el mensaje *Access denied* esperado.
- Revisé que las evidencias no contuvieran correos ni claves.

> Nota de privacidad: las rutas muestran el nombre de usuario del sistema (`josue`). No es información sensible, por eso lo dejé así. Para reproducir la práctica solo hay que cambiar la ruta (sección 2).

## 7. Fuentes

- Wikipedia, «Anexo:Entidades federativas de México por superficie, población y densidad»: https://es.wikipedia.org/?curid=5897912 (consultada el 11/11/2026). Es la fuente de los datos de `salida/entidades.csv`.
- Documentación de MCP: https://modelcontextprotocol.io
- MCP en Claude Code: https://code.claude.com/docs/en/mcp
- Servidores `filesystem` y `memory`: https://github.com/modelcontextprotocol/servers
- Servidor `playwright`: https://github.com/microsoft/playwright-mcp
- Registro oficial de servidores: https://registry.modelcontextprotocol.io
