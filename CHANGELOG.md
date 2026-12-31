# Changelog

## [Unreleased]

### Desarrollo

- En Linux local, `make deps-smx` reutiliza una caché compartida de paquetes de SourceMod.

### Cambiado

- El perfil deja de modificar `sv_alltalk`, `sv_voiceenable`, `sv_log_onefile`, `sv_logbans` y `sv_allow_lobby_connect_only`. Configura estos valores en el `autoexec.cfg` o `server.cfg` del servidor.

- El modo respeta los valores del servidor para `coinflip_delay` y `teamflip_delay`. Ambos plugins usan `-1` por defecto, sin tiempo de espera.

- ReadyUp usa los valores del servidor para `l4d_ready_delay`, `l4d_ready_enable_sound` y `l4d_ready_chuckle`. El perfil mantiene `l4d_ready_survivor_freeze 0`.

- Confogl gestiona `l4d_ready_enabled 1` y el nombre del perfil (`l4d_ready_cfg_name`) durante la partida y restaura ambos valores al finalizar.

- El modo deja de iniciar y reiniciar los controles de cliente. Refined los mantiene activos con `anticheat/l4d2_cvar_tracking.smx`.

- El modo usa Player Skills y Player Stats desde la configuración compartida de Refined. Se retiraron las cargas y variables de estadísticas anteriores.

## [1.1.2] - 2026-11-20

### Corregido

- Retirados `l4d2_steady_boost` y sus cvars tras su retirada de la base competitiva.
- En Death Toll 2, la rejilla del túnel ya impide que píldoras y arrojables queden fuera de alcance.

## [1.1.1] - 2026-11-19

### Cambiado

- El ZIP instalable reúne las cuatro variantes del modo, sus filtros Stripper
  y los plugins recompilados junto con sus fuentes y gamedata.

- Las cuatro variantes de SuperVanilla usan `fix_pill_pass` con pase por recarga, como ZoneMod.

### Corregido

- Los cuatro perfiles de SuperVanilla usan Plugin Manager al salir del modo.

### Desarrollo

- Make y GitHub Actions compilan los plugins y validan el contenido del ZIP.
