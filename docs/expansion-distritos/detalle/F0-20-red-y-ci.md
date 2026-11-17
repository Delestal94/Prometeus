# F0 · Grupo 20 — Red, rendimiento, QA y CI (detalle)

> Carril 5 de la rutina `desarrollador`. Todo cambio de RPC elige `PROTOCOL_VERSION` (hoy 28,
> `network_manager.gd:68`) como dice `docs/convenciones-godot.md` §6. Siempre `auditor-red` antes del PR.

### D-2001 · Modelo de autoridad del modo Empresa — A · Opus 5.5 · xhigh · Aviso: no · F0
**[x] Hecho (2026-10-04, PR #320)** — [`diseno/red-autoridad.md`](../diseno/red-autoridad.md): 4 RPC de `CompanyNet`, 10 reglas, las 20 acciones con petición, validación y evento, eventos del host, snapshot; aprobada por `auditor-red`.
**Depende de:** D-0201
**Qué:** subsección "Red" de la arquitectura de la expansión. Tabla por estado:

| Estado | Dueño | Cómo viaja |
|---|---|---|
| plata, día y reloj | host | RPC del host (D-0219) |
| stock | host | eventos |
| pedidos | host | eventos |
| layout | host | eventos |
| bloqueos | host | eventos |
| posición de cajas sueltas | host | sincronizador de `DeliveryPackage` como hoy |
| cajas en mano | host (el que la lleva propone la pose) | predicción N-217 |
| vehículos | host | como hoy |

Cada acción de cliente (tomar producto, colocar en la caja, encintar, despachar, comprar) es una
**petición** al host, que valida y responde con el evento. Nada de estado de negocio en
`MultiplayerSynchronizer` por tick.
**Hecho cuando:** la tabla cubre las 20 acciones del corte vertical y `auditor-red` la aprobó.

### D-2002 · Presupuesto de ancho de banda del modo Empresa — A · Opus 5.5 · high · Aviso: no · F0
**[x] Hecho (2026-10-22, PR #739)** — galpón, una salida y 2 vehículos lejos medidos con 4 y 8 (modelo con techo de Steam + ENet real, `test_company_bandwidth_budget`); entran los seis y el test exige todos (con `net_vehicle` de D-0302.2.b.4.b: galpón 9,4 / 6,1 y 20,9 / 12,9-13,0, salida 28,2 / 19,4-20,6 y 39,7 / 24,6-26,6, 2 lejos 42,2 / 32,5-33,0 y 53,6 / 36,0-38,4 KB/s), con D-2002.5 la caja en la mano sin pose. Números y culpables en `docs/rendimiento-pc.md`. Queda rehacer el galpón con `bot_company_day` ([`revisar/D-2002.5.md`](../revisar/D-2002.5.md)).
**Depende de:** D-2001
**Qué:** medir con el overlay de red (N-216) un día de `bot_company_day` con 4 peers ENet locales. El
presupuesto queda en `docs/rendimiento-pc.md`:
- ≤ 24 KB/s por cliente en el galpón;
- ≤ 40 KB/s con una salida afuera;
- ≤ 64 KB/s con 2 vehículos lejos (decisión mapa continuo, punto 6).
Si se pasa: lista de culpables, en orden.
- [x] **D-2002.1** Galpón (4 y 8 jugadores): modelo + medición ENet; falla si con 4 jugadores pasa 24 KB/s.
- [x] **D-2002.2** Una salida afuera (≤ 40 KB/s) y 2 vehículos lejos (≤ 64 KB/s), con 4 y 8 jugadores: 4 entran en lo que se cuenta (el test lo exige; salvedades en D-2002.4); 8 se pasan en el modelo, culpables en `docs/rendimiento-pc.md`. Revisar: [`revisar/D-2002.2.md`](../revisar/D-2002.2.md).
- [x] **D-2002.4** (2026-10-22, PR #702) Contado lo que faltaba (`care_state` real de 912 B a su ritmo, una caja en la mano por cada uno que carga en el galpón, pulsos de keepalive desfasados por cliente, la camioneta estacionada esperada con `is_resting()`, test con 2 camionetas en `test_company_multi_vehicle`) y 4 palancas solo en Empresa: camioneta cada 0,03 s, sentados a 15/s, keepalive que no despierta, `care_state` cada 0,2 s ([decisión](../../decisiones/2026-10-22-palancas-ancho-de-banda-salidas.md)); `FULL_CREW_FITS["far"]` = true; la salida con 8 sigue afuera. Sin cambio de protocolo. Revisar: [`revisar/D-2002.4.md`](../revisar/D-2002.4.md).
- [x] **D-2002.3** Galpón con 8 jugadores dentro de 24 KB/s: juntar las poses reenviadas en paquetes propios del host (~21,6 KB/s; cambia quién manda las poses: un espejo de cada jugador en el host o un RPC por lote, y suma un tick de latencia) o bajar el envío del jugador en el galpón a 15/s (~19,7 KB/s).
- [x] **D-2002.5** (2026-10-22, PR #739) La caja en la mano de un jugador a pie no manda su pose (el host mutea su `NetRestThrottle`: una cada 5 s) y cada peer la dibuja con `PlayerCarry.hands_pose()` de su copia del jugador; `hold_offset` sale de la replicación (98 B por caja en vez de 150); al soltarla queda donde se dibujó hasta la primera pose nueva. Salida con 8: 67,3 → 39,0 (ENet 54,0 → 25,0-26,7); con `net_vehicle` mezclado, 39,7 (ENet 24,6-26,6); el galpón cuenta una caja en la mano por jugador (muteada: 0,1-0,2 KB/s; a 30/s habrían sido ~58 con 8); `FULL_CREW_FITS["trip"]` = true. Todos los modos; protocolo 60 ([decisión](../../decisiones/2026-10-22-caja-en-la-mano-sin-pose.md)). Pendiente: rehacer el galpón con `bot_company_day`. Revisar: [`revisar/D-2002.5.md`](../revisar/D-2002.5.md).
**Hecho cuando:** los números están medidos y anotados con commit y fecha.

### D-2003 · Eventos de negocio por RPC confiable con número de secuencia — A · Opus 5.5 · xhigh · Aviso: sí (`network_manager.gd`) · F0
**[x] Hecho (2026-10-04, PR #336)** — `company_net.gd` (`CompanyNet`, hijo de `CompanyRoot`): `_request` / `_apply_event` con `seq` / `_rejected`, `units_take`, `units_store` y `snapshot_request`; protocolo 29; `test_company_net`. Snapshot en D-2004.
**Depende de:** D-2001, D-0210, D-0211
**Qué:** `scripts/core/company/company_net.gd` (hijo de `CompanyWorld`), con un solo RPC
`_apply_event(seq: int, kind: StringName, data: Dictionary)` (reliable, host → todos) y un RPC
`_request(kind, data)` (cliente → host, con `RpcGuard`).
- Cada evento modifica `Inventory`/`OrderBook`/`CompanyState` igual en todos.
- Si un cliente detecta un hueco en `seq`, pide un snapshot (D-2004).
- `PROTOCOL_VERSION` → siguiente número según §6.
**Test** `test_company_net`: 2 peers. El cliente pide mover 3 productos y el host lo valida y aplica en
los dos. Una petición inválida (más de lo que hay) se rechaza sin cambiar nada. 100 eventos seguidos dejan
`Inventory` igual en los dos (comparar `to_dict`).
**Hecho cuando:** el test pasa y `auditor-red` no tiene BUG/RIESGO alto.

### D-2004 · Join tardío y snapshot — A · Opus 5.5 · xhigh · Aviso: sí (`network_manager.gd`) · F0
**[x] Hecho (2026-10-04, PR #344)** — `CompanyNet`: `_snapshot` en trozos (protocolo 30), `snapshot()` / `send_snapshot()` / `apply_snapshot()`, envío al quedar listo el peer y al pedirlo, `company_state_restored`, partes con `add_snapshot_part()`; `test_company_late_join`. Faltan las partes de tareas que todavía no existen (`red-autoridad.md` §6).
**Depende de:** D-2003
**Qué:** al entrar un peer a mitad de día, el host manda `CompanyState.to_dict()` + `Inventory` +
`OrderBook` + layout + bloqueos + `seq` actual en un solo RPC comprimido (`var_to_bytes` +
`compress`). Tope de 64 KB; si pasa, se parte en trozos. El mismo snapshot sirve para recuperar huecos de
`seq`.
**Test** `test_company_late_join`: el peer 2 entra después de 50 eventos y queda igual que el host; un
snapshot de un galpón con 300 unidades de stock pesa < 64 KB.
**Hecho cuando:** el test pasa.

### D-2005 · El host se va a mitad de día — A · Opus 5.5 · high · Aviso: sí (`hud_pause.gd`, `level_base.gd` si se reusan) · F0
**[x] Hecho (2026-10-12, PR #387)** — cliente: `CompanyRoot` en `server_disconnected`/`session_failed` arma el resumen (`CompanyInterruptedDay` sobre `DaySummary`), recupera su empresa, congela el mundo y vuelve al menú, que muestra la línea; host: carga el slot al entrar y al cerrar su mundo guarda con `interrupted: true` (manos → `floor:0`), que carga ese día desde la apertura; `test_company_host_leaves`.
**Depende de:** D-2003, D-0206
**Qué:** como N-222. Cuando el host se desconecta, los clientes ven el resumen parcial del día y vuelven
al menú. El host, si sigue vivo (se cerró la sesión de red), **guarda** el estado al último evento
aplicado.
**Test** `test_company_host_leaves`: cortar el host a mitad de día deja a los clientes en el menú con el
resumen, sin errores. El save del host tiene el día en curso marcado `interrupted: true` y al cargarlo
arranca ese día desde la apertura.
**Hecho cuando:** el test pasa.

### D-2006 · Un cliente se cae y vuelve — B · Opus 5.5 · high · Aviso: sí (`network_manager.gd`) · F0
**[x] Hecho (2026-10-12, PR #400)** — `CompanyNet`: al irse un peer (`peer_removed`, `peer_disconnected` o `peer_returned` con el mismo id) el host suelta lo de `hands:<peer>` en un `floor:<n>` nuevo a sus pies; petición crítica `units_drop`; bultos con posición en `FloorBundles` (snapshot `floor`), tomables con `units_take`; protocolo 33; `test_company_rejoin`.
**Depende de:** D-2004
**Qué:** reusar el reingreso de N-221 (slot de color, `_displaced_players`). Lo que tenía en las manos
se suelta en el piso al caerse (evento `hands → floor`). Al volver recibe el snapshot.
**Test** `test_company_rejoin`: el cliente se cae con 2 productos en la mano. Los productos quedan en el
piso del host, el stock total no cambia y al volver ve el mismo stock.
**Hecho cuando:** el test pasa.

### D-2007 · `RpcGuard` en todos los RPC nuevos — A · Opus 5.5 · medium · Aviso: no · F0
**[x] Hecho (2026-10-12, PR #375)** — `test_rpc_guard` ya recorría todo `res://`; ahora fija `EXPANSION_DIRS` (`scripts/core/company/`, `scripts/gameplay/business/`), exige `CompanyNet._request` entre los RPC y prueba un RPC de negocio temporal (texto dentro del test): sin guardas lo marca, con guardas pasa.
**Depende de:** D-2003
**Qué:** ampliar el test de N-238 que recorre los RPC del proyecto para que incluya
`scripts/core/company/` y `scripts/gameplay/business/`. Cada `@rpc("any_peer")` debe pasar por
`RpcGuard`.
**Hecho cuando:** el test falla con un RPC nuevo sin guarda (se prueba agregando uno temporal dentro del
test) y pasa con el código real.

### D-2008 · `PROTOCOL_VERSION` de la expansión — A · Opus 5.5 · low · Aviso: sí (`network_manager.gd`) · F0
**[x] Hecho (2026-10-12, 5257be0, PR #336)** — ya estaba: D-2003 subió a 29 con el primer RPC de negocio y cada PR siguiente sube según §6 con su línea `## N: …` en el historial de `network_manager.gd` (30 dice "expansión"); el historial hace de tabla de §6.
**Depende de:** D-2003
**Qué:** un solo aumento para el primer PR que agrega RPC de negocio. Los siguientes PRs de la expansión
que cambien RPC suben de nuevo según §6, y la tabla de §6 anota "expansión" en el motivo.
**Hecho cuando:** el número subió y `docs/convenciones-godot.md` §6 tiene la fila.

### D-2009 · Lobby de Steam con nombre de empresa y día — B · Opus 5.5 · medium · Aviso: sí (`net_session.gd`) · F0
**[x] Hecho (2026-10-12, PR #418)** — `NetSteamPresence` (módulo `net_session`, `NetSession.steam_presence`): guarda la metadata del lobby y la rich presence, las escribe con Steam (lobby: solo el dueño, al crearse y en cada cambio) y sin Steam solo las guarda; `CompanyLobbyMeta` arma `company_name`/`company_day` (texto) y `status` traducido (`UI_COMPANY_PRESENCE`, `UI_COMPANY_PRESENCE_UNNAMED`), sin empresa activa las claves en `""` (Steam las borra); `CompanyRoot` lo publica al subir el mundo, en cada `day_phase` y con el snapshot del cliente, y lo limpia al salir. Sin cambio de protocolo; `test_company_lobby_meta`, `test_net_steam_presence`, `test_company_root`. Falta la prueba con Steam real ([`revisar/D-2009.md`](../revisar/D-2009.md)).
**Depende de:** D-0202
**Qué:** metadata del lobby `company_name` y `company_day`. Rich presence `"Empresa <nombre> — día N"`
(texto traducible). Sin Steam (ENet), se ignora.
**Test:** la parte sin Steam: `test_company_lobby_meta` verifica que el diccionario de metadata se arma
bien con y sin empresa activa.
**Hecho cuando:** el test pasa. La prueba real con Steam queda para la build de la PC.

### D-2010 · Save de empresa en la nube de Steam — B · Opus 5.5 · medium · Aviso: no · F0
**[x] Hecho (2026-10-21, PR #541)** — la ruta `user://saves/company/<slot>.json` (`CompanySave.SAVE_DIR`) figura en la fila "Guardado en la nube" de [`docs/marketing/estado-steam.md`](../../marketing/estado-steam.md) con su raíz de Auto-Cloud en Windows y Linux; `test_company_cloud_paths` falla si un script de la expansión escribe un `user://` fuera de esa carpeta (o de `EXCLUDED`). N-914 sigue ⏸ M5: al hacerla, copia esta ruta a `steam-cloud.md`. Prueba con Steam real: [`revisar/D-2010.md`](../revisar/D-2010.md).
**Depende de:** D-0206, N-914
**Qué:** que `user://saves/company/` quede dentro de las rutas de Auto-Cloud que define N-914. Si N-914
no está hecha, anotar la ruta en su tarea.
**Hecho cuando:** la ruta figura en la configuración de Auto-Cloud documentada.

### D-2011 · `bench_company` en CI — A · Opus 5.5 · high · Aviso: sí (`.github/workflows/`) · F0
**[x] Hecho (2026-10-22, PR #731)** — D-2011.1: la etapa `drive` sube al jugador a la van de la flota (`bot_company_van.gd`), mantiene el acelerador `--seconds` y dobla hacia la Avenida Este (`steer_toward`/`drive_target`) con cámara de persecución (`chase_pose`); el resumen suma `drive_frames`, `drive_frame_ms_p50/p95`, `drive_draw_calls`, `drive_objects`, `drive_metres`. CPU 30 s: 554 m, pasa la entrada de Centro (x = 256). Revisar: [`revisar/D-2011.1.md`](../revisar/D-2011.1.md).
Antes (parcial, 2026-10-12, PR #428) — `tests/bench_company.gd` abre `company_root.tscn` (save en `user://bench_company`, se borra), recorre el galpón con una cámara por un camino fijo (vuelta a x ±18, z ±10 desde `SPAWN` y barrido por la puerta hacia las losas de zonas) e imprime `BENCH_COMPANY key=value` (objects, nodes, draw_calls, physics_bodies, frame_ms p50/p95, memory_static_kb) y `BENCH_COMPANY_OK`; paso informativo "Measure company world performance" en `tests.yml` (`|| true`); `test_company_bench`. Falta D-2011.1.
**Depende de:** D-0214
**Qué:** `tests/bench_company.gd`, como `bench_drive`.
- **Qué hace:** arranca el mundo de la empresa, recorre el galpón con la cámara por un camino fijo de
  30 s y después maneja 30 s hacia Barrio Centro.
- **Qué imprime:** `objects`, `nodes`, `draw_calls`, `physics_bodies`, ms por frame (p50, p95) y KB de
  memoria estática.
- **CI:** paso nuevo en `tests.yml` junto a "Measure rendered performance". Solo informa, no falla
  (los FPS de CI no valen).
- [x] **D-2011.0** Recorrido del galpón, resumen y paso de CI.
- [x] **D-2011.1** Etapa de manejo 30 s hacia Barrio Centro (`_stage_drive()` hoy imprime `drive: not_available`): cuando el mundo de la empresa tenga vehículo y calle (D-0304, D-1501).
**Hecho cuando:** CI imprime los números en un PR y la PC los puede repetir.

### D-2012 · Presupuesto de rendimiento — A · Opus 5.5 · medium · Aviso: no · F0
**[~] Parcial (2026-11-07, PR pendiente)** — Falta D-2012.4: el número medido por `pc-build`; la rutina no corrió, se midió a mano con su comando y con la PC ocupada, y por eso los FPS son un piso. La tabla está en `docs/rendimiento-pc.md` con la primera fila medida con ventana (preset medio, RTX 4060 Ti): FPS 186-248 y 2 cuerpos activos entran, **5.632 draw calls de pico y 15.210 nodos no**; Centro 140-165 FPS entra. `bench_company` suma `--quality` (medio por defecto), FPS, picos, cuerpos despiertos, las partes de la vuelta, `centro_*` y `BENCH_COMPANY_BUDGET`; los conteos del galpón se toman antes de manejar. `pc-build` lo corre y deja los cinco valores en la "Serie del presupuesto" de esa doc, entren o no. Con D-2012.2 (2026-11-11) las cinco líneas entran (PC ocupada: los FPS siguen sin valer); falta D-2012.3 (la compuerta de CI) y D-2012.4 (el número de `pc-build`). Revisar: [`revisar/D-2012.md`](../revisar/D-2012.md).
**Depende de:** D-2011
**Qué:** tabla en `docs/rendimiento-pc.md`, con la GPU de la PC y el preset medio:

| Situación | FPS | Draw calls | Cuerpos físicos activos | Nodos |
|---|---|---|---|---|
| Galpón por defecto | ≥ 90 | ≤ 900 | ≤ 400 | ≤ 6000 |
| Galpón grande lleno | ≥ 60 | — | — | — |
| Manejando por Centro | ≥ 75 | — | — | — |

Las PRs de la expansión que bajen más de 10 % la situación que tocan llevan "(perf)" y una tarea.
- [x] **D-2012.0** Tabla, primera medición y `BENCH_COMPANY_BUDGET`.
- [x] **D-2012.1** Draw calls: las celdas fijadas más allá de `CELL_LOAD_RADIUS` no se dibujan (quedan su colisión y sus nodos) y muestran su impostor. Ocultarlas bajó la vista por la puerta de 4.707 a 959 draw calls; hacia Centro quedan 2.259, que es D-2012.2. Toca `modules/world_cells` (zona compartida) y cambia lo que se ve de lejos: con `revisor-visual`. **Hecho (2026-11-07, PR pendiente):** `WorldCellGrid` estaciona la celda (`update()` suma `park` y `wake`, `is_parked()`) y `WorldCellStreamer` la esconde con su impostor; el pico de draw calls bajó de 5.630 a 2.588 y sigue pasado por la vista hacia Centro; a la altura del jugador cambia como mucho el 0,02 % de los píxeles. Medido en `docs/rendimiento-pc.md`. Revisar: [`revisar/D-2012.1.md`](../revisar/D-2012.1.md).
- [x] **D-2012.2** Nodos: bajar los 15.210 del galpón a ≤ 6000. Lo principal es `camino_*` (5.670 nodos, 4.313 mallas) y cada pieza de calle (37 nodos, 17 mallas, `RouteSegment`): hornear o agrupar por celda, como `DressingBatcher` en las rutas. Si no alcanza, `corte-vertical.md` manda: se recorta decorado de Centro, no el bucle. **[x] Hecho (2026-11-11, PR #865)** — las piezas de calle de cada celda se hornean en pocas mallas (`StreetBatcher` sobre `StaticMerger`, segunda pasada del streamer, unas ramas por cuadro) y las piezas chicas de las casas tienen rango de dibujo (`WorldQuality.set_view_range`): nodos 15.363 → 5.177 y pico de draw calls 2.598 → 746, con ventana a 1920×1080 en medio, `BENCH_COMPANY_BUDGET_OVER 0` (PC ocupada: FPS no válidos); se ve igual en `render_company_far` y `render_company_edges`. Cada tipo de pieza se arma una vez en la carga (`warm_pieces`, R-09). Revisar: [`revisar/D-2012.2.md`](../revisar/D-2012.2.md).
- [ ] **D-2012.3** Compuerta de conteos en CI (riesgos R-08, R-09), cuando D-2012.1 y D-2012.2 entren: el paso falla con `BENCH_COMPANY_BUDGET` en OVER de draw calls, cuerpos o nodos. Los FPS siguen informando. Hoy fallaría en todos los PRs. Antes de activarla, comparar el log de CI de un PR con la medición de la PC: CI no fija la resolución (sus líneas salen `off budget setup`) y a los pocos FPS del render por software el pico de draw calls puede perderse la vista peor.
- [ ] **D-2012.4** Primera corrida de `pc-build` con la PC libre: da la fila `Galpón por defecto (medido)` limpia, abre la "Serie del presupuesto" con un número de la rutina y cierra el "Hecho cuando". Si la tarea del Programador sigue deshabilitada, no llega sola: es lanzarla o correr el paso 2 de `.claude/rutinas/pc-build.md` a mano con la PC libre.
**Hecho cuando:** la tabla está y la primera fila tiene un número medido por `pc-build`.

### D-2013 · Sin fugas en un día y en diez — A · Opus 5.5 · high · Aviso: no · F0
**Depende de:** D-0214, D-2016
**Qué:** `tests/test_company_leaks.gd`. Corre `bot_company_day` 1 día y después 10 días seguidos
acelerados. Cuenta `Node.get_orphan_node_ids()` y `Performance.OBJECT_COUNT` al cierre de cada día.
**Hecho cuando:** los huérfanos son 0 y los objetos crecen < 2 % entre el día 2 y el 10.

### D-2014 · Filtros de tests de la expansión — A · Opus 5.5 · low · Aviso: no · F0
**[x] Hecho (2026-10-04, PR #269)** — `tools/run-tests.sh company` = prefijos `EXPANSION_PREFIXES` (incluye los nombres que ya dan las tareas: `test_day_cycle`, `test_order_book`, `test_road_graph`…); `test-run-tests.sh` lo prueba.
**Depende de:** —
**Qué:** convención de nombres. Todos los tests de la expansión empiezan con `test_company_`,
`test_zone_`, `test_fleet_`, `test_order_`, `test_box_`, `test_inventory`, `test_product_`, `test_gate_`
o `test_world_`. Documentar en `tools/run-tests.sh --help` (o su encabezado) que `company` es el filtro
de la expansión.
**Hecho cuando:** `tools/run-tests.sh company` corre los tests de la expansión que ya existan.

### D-2015 · Tests afectados en el `pre-push` — A · Opus 5.5 · low · Aviso: no · F0
**[x] Hecho (2026-10-04, PR #294)** — `tools/affected-tests.sh` (lo llama el hook) suma el filtro `company` cuando cambian las carpetas de la expansión; `tools/test-affected-tests.sh` lo prueba en CI.
**Depende de:** D-2014
**Qué:** el hook `pre-push` decide qué tests corren según las carpetas tocadas. Agregar el mapeo
`scripts/core/company/`, `scripts/gameplay/business|districts|fleet/`, `data/products|zones|vehicles|boxes|suppliers|gates/`
→ filtro `company`.
**Hecho cuando:** un push que toca solo `data/products/` corre los tests `company` y nada más (visible en
la salida del hook).

### D-2016 · Bot `bot_company_day` y guion de QA — A · Opus 5.5 · high · Aviso: no · F0
**[~] Parcial (2026-10-22, PR #740)** — el bot maneja por el grafo hasta Centro y vuelve (D-2016.3); desde D-2016.4 (primera parte, 2026-11-11) juega por los caminos del juego y termina `BOT_FAIL stubs=4` hasta que caigan sus atajos (ver D-2016.4 abajo). Antes: D-2016.1: `tests/bot_company_day.gd` abre `company_root.tscn` (save temporal), espera el `OPENING`, corre las 9 etapas (todas `not_implemented`, cada una con la tarea F1 que la llena), imprime `BOT_COMPANY key=value` y `BOT_OK`/`BOT_FAIL stages_missing=<n>`, con timeout duro; apartado "Modo Empresa" en `docs/qa-recorrido.md`; `test_company_bot_day`. D-2016.2 en parte (2026-10-19, PR pendiente): `receive_pallet`, `shelve_stock`, `take_orders`, `pack_boxes`, `dispatch` y `close_day` son reales (palets del proveedor, `units_take`/`units_store` por `CompanyNet`, pedidos de `OrderGenerator` en `CompanyTrips.book`, armado con `BoxDispenser`/`PackingStation` hasta PACKED, `DispatchZone` + `DispatchRules` + `load_into`, `DayCycle` hasta SUMMARY y guardado/carga); `drive`, `deliver` y `return` siguen `not_implemented` con su tarea (D-0302.2/D-1501, D-0311, D-0307) y el bot termina `BOT_FAIL stages_missing=3`. Revisar: [`revisar/D-2016.md`](../revisar/D-2016.md). D-2016.2 `deliver` y `return` (2026-10-22, PR pendiente): la van (su id, sin nodo) cruza el portón de `CompanyTrips` hacia afuera y vuelve; en cada parada la casa es del `HouseMap` de su zona, la puerta cobra con `OrderSettlement.settle` y el viaje lo anota con `Trip.record_settled()` (nuevo); al volver, el viaje cierra sin fallados y `TripResult` cuenta la entrega. El bot encontró que `OrderGenerator` inventaba casas `<zona>_house_<n>` que no están en el mapa: ahora nombra una casa del `HouseMap` donde la zona tiene ([decisión](../../decisiones/2026-10-22-pedidos-casas-del-mapa.md)). Queda `drive` y el bot termina `BOT_FAIL stages_missing=1`. Revisar: [`revisar/D-2016.2.md`](../revisar/D-2016.2.md). D-2016.2 `drive` (2026-10-22, PR pendiente): la van de la flota (`CompanyFleet`, el nodo real) la maneja el jugador (abre la cabina, `SeatPoint.interact`, acelerador) fuera del playón y el portón de `CompanyTrips` arranca el viaje solo; `return` vuelve marcha atrás hasta que el viaje se cierra y el jugador se baja; ya nadie le da posiciones al portón a mano (`tests/bot_company_van.gd`). Las 9 etapas son reales y el bot termina `BOT_OK`. Revisar: [`revisar/D-2016.2-drive.md`](../revisar/D-2016.2-drive.md).
**Depende de:** D-0214 (se completa a medida que existen las piezas de F1)
**Qué:** `tests/bot_company_day.gd` (`extends SceneTree`). Juega el modo Empresa con N jugadores
simulados (peers ENet locales o actores locales).
- **Pasos:** recibir el palet del proveedor, guardar en estantes, tomar los pedidos, armar cajas,
  despachar, manejar con piloto automático por el grafo de calles (D-0304) hasta las casas, entregar,
  volver, cerrar el día.
- **Al final imprime:** plata, entregas, roturas, errores de armado, tiempo por etapa y una línea
  `BOT_OK` o `BOT_FAIL <motivo>`.
- **Guion:** un apartado "Modo Empresa" en `docs/qa-recorrido.md` para `probador-qa`.
- [x] **D-2016.1** Esqueleto: arranca el mundo y espera el `OPENING`. Imprime `BOT_FAIL not_implemented:<etapa>`
  para cada etapa que todavía no existe, sin colgarse.
- [x] **D-2016.2** Etapas, a medida que las tareas F1 se cierran (cada PR de F1 suma la suya). Hechas: 9 de 9.
- [x] **D-2016.3** (2026-10-22, PR pendiente: piloto `drive_to` en `tests/bot_company_van.gd` por `RoadNavigator.route`, la van llega a la calle de cada parada de Centro y vuelve al playón; `off_road_max` 0 m en la ida, `BOT_OK` en 161 s; la puerta sigue con `OrderSettlement` porque el modo Empresa no tiene entrega en la casa; `test_company_bot_autopilot`; revisar: [`revisar/D-2016.3.md`](../revisar/D-2016.3.md)) `drive` lleva la van con piloto automático por el grafo de calles hasta las casas de sus paradas (y `return` la trae por el mismo camino), cuando el grafo esté en el mundo de la empresa (D-0314.a, `use_graph`); `deliver` deja la caja en la puerta cuando la entrega en la casa exista (D-0311).
- [~] **D-2016.4** **[~] Parcial (2026-11-11, PR #866)** — primera parte: el bot juega por los caminos del
  juego (peticiones `units_*` y `box_*` en las estaciones del mundo, cajas en las manos, tablero de despacho y Cargar,
  guardado del juego en `SUMMARY`), arma y entrega **6 cajas**, juega un segundo jugador real del equipo, imprime
  `BOT_STUB` por cada atajo (bloquea `BOT_OK`) y mide `profit`, `engine_errors` e `idle_max_s_<peer>`; límite duro
  1200 s; las cajas rotas en la salida (D-0710.d) cuentan en `breaks`; `CompanyShed.station_for` resuelve las mesas (`table:<uid>`). Con 1 jugador: 9 etapas `ok`,
  `BOT_FAIL stubs=4`; con 2 además `idle_2` de 157 a 342 s (el que se queda se queda sin stock); 4 de 6 cajas se rompen en la salida (D-0710.d). Quedan los atajos
  `pallet_unload` (D-0607.c), `table_use` (D-0701.b), `order_claim` (D-0804 / D-0807) y `door_settle` (D-0340 +
  D-0815.b), y el ocio del segundo jugador. Revisar: [`revisar/D-2016.4.md`](../revisar/D-2016.4.md);
  [decisión](../../decisiones/2026-11-11-bot-empresa-caminos-reales.md).
  Tarea original (revisión D-0140, [revisión D-0140](../diseno/revision-diseno.md) §5) Sin etapas simuladas: `deliver` pasa por la puerta del
  mundo (`DeliveryHouse`, D-0340) y el bot no llama `OrderSettlement` por su cuenta; arma **6 cajas**; el alquiler lo
  cobra el juego al cierre (D-0509.b); registra por jugador el mayor tramo sin caja ni volante (≤ 120 s); corre
  también con `--players=1`. Cada etapa que siga simulada imprime `BOT_STUB <etapa>` y bloquea `BOT_OK`.
**Hecho cuando:** con todo F1 cerrado imprime `BOT_OK` sin ningún `BOT_STUB` con 1 y con 2 jugadores, y es el criterio de
cierre de D-0111 (la compuerta F1 → F2 de `.claude/rutinas/desarrollador.md` §2).

### D-2017 · QA de red par y trío en modo Empresa — B · Opus 5.5 · high · Aviso: no · F0
**Depende de:** D-2016, D-2003
**Qué:** variante de `bot_company_day` con 2 y 3 peers que comparan `CompanyState.to_dict()` al cierre
del día. El guion de `probador-qa` suma "Empresa en red".
**Hecho cuando:** los 3 peers terminan con el mismo diccionario y no hay `ERROR` en ninguno de los logs; el armado, el
despacho y la puerta corren con el armador o el repartidor en un cliente, no en el host (revisión D-0140). Antes,
`bot_company_day` dice en su encabezado qué acciones siguen fuera de `CompanyNet._request`.

### D-2018 · Módulos nuevos en `portability-check.sh` — A · Opus 5.5 · low · Aviso: no · F0
**[x] Hecho (2026-10-12, a1374c1, PR #428)** — ya estaba: `portability-check.sh` descubre solo cada `modules/<x>/` con `module.cfg` y `check_modules.py` (CI, lint) rechaza un módulo sin `module.cfg` o sin `tests/test_*.gd`; el run de main de a1374c1 da `OK day_clock`, `OK world_cells`, 25/25. `inventory`, `order_queue` y `build_grid` entran solos cuando D-0221, D-0222 y D-0225 los creen.
**Depende de:** D-0220
**Qué:** cada `modules/<nuevo>/` (`day_clock`, `world_cells`, `inventory`, `order_queue`, `build_grid`)
tiene `module.cfg` y `tests/`, y `tools/portability-check.sh` lo recorre (si los descubre solo, verificar
que aparezcan en la salida).
**Hecho cuando:** CI muestra cada módulo nuevo pasando solo en un proyecto vacío.

### D-2019 · Build de Windows con la expansión — B · Opus 5.5 · medium · Aviso: no · F0
**[x] Hecho (2026-11-07, PR pendiente)** — La build de la PC arranca el modo Empresa: export release de "Windows Desktop" (143 MB) sin errores, `tools/export/smoke-company.sh` da `Empresa OK` y con ventana, en la RTX 4060 Ti, llega al mundo con el log limpio (fila 2026-11-07 de `docs/rendimiento-pc.md`). `test_release_build` exige `export_filter="all_resources"`, que el `exclude_filter` no deje afuera nada del Modo Empresa ni ninguna ruta que el juego nombre (salvo `DEBUG_ONLY_PATHS`, con sus guardas) y que `pc-build.md` use el smoke. Se arregló la fuga que el smoke destapó: el `OrderBook` propio de `CompanyTrips` no se liberaba. Pendientes en [`revisar/D-2019.md`](../revisar/D-2019.md).
**Depende de:** D-0214
**Qué:** verificar que `export_presets.cfg` incluye `data/products|zones|vehicles|boxes|suppliers|gates/`
y `scenes/company/`; si filtra recursos, agregarlos. Pedido a la rutina `pc-build`.
**Hecho cuando:** la build de la PC arranca el modo Empresa (anotado en el informe de `pc-build`).

### D-2020 · Smoke del ejecutable en modo Empresa — B · Opus 5.5 · medium · Aviso: sí (`.github/workflows/release.yml`) · F0
**[~] Parcial (2026-11-11, PR #859)** — `release.yml` corre `tools/export/smoke-company.sh builds/linux` después del export y antes de los zips, y el paso falla si la última línea no es `Empresa OK` (arranque al menú, arranque con `--autostart-company` de unos 6000 cuadros, el guardado de la empresa y la sonda dentro del `.pck`); en Windows, con una build nueva de `main`, da `Empresa OK`. Una corrida manual ya no publica nada. `test_release_build` lo exige. Falta la corrida en GitHub (Linux). Revisar: [`revisar/D-2020.md`](../revisar/D-2020.md).
**Depende de:** D-2019
**Qué:** el smoke de `release.yml` hoy arranca el juego. Agregar una segunda corrida con
`--autostart-company` (el script corre unos 6000 cuadros, cerca de un minuto; `SMOKE_COMPANY_FRAMES` lo sube) que falle si el log tiene `SCRIPT ERROR` o `ERROR`. `tools/export/smoke-company.sh`
(D-2019) ya hace eso y contempla Linux, aunque ahí todavía no se probó; con `timeout` a secas no alcanza (matar el proceso ensucia el log).
**Hecho cuando:** el workflow tiene el paso y pasa en la siguiente release.
