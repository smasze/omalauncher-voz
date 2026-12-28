# Omalauncher voz

Build derivado de [Omalauncher](https://github.com/SimonSchubert/omalauncher) con **conversación de voz continua** para hablar con [Cortex](https://github.com/smasze/cortex) desde el teléfono.
Es la app que corre en el Pixel de Santiago como `dev.omalauncher.voz` ("Omalauncher voz").

## Qué agrega sobre el upstream

- **Escucha continua**: después de la respuesta hablada del agente, el micrófono se abre solo (pausa de 800 ms); no hay que tocar el orbe entre turnos (`VoiceScreen.kt`, `AssistScreen.kt`, `Talk.kt`).
- **Terminar**: con el botón **detener** (ahora visible mientras escucha), tocando el orbe mientras escucha, o dejando 30 s sin hablar tras una respuesta (`waitStop` ya existía).
- Queda callado mientras se mira una imagen, se escribe, se elige agente o voz, se abren los ajustes de voz o la pantalla está oculta; con aprobaciones pendientes sí escucha para que se puedan contestar hablando.
- **Identidad propia**: `applicationId = dev.omalauncher.voz` y nombre "Omalauncher voz", para convivir con el Omalauncher de Play (desinstalar el de Play borra su Linux y sus widgets).
- Firma propia estable (clave en los secrets del repo): las actualizaciones de este repo se instalan encima sin perder datos.

Todo el cambio vive en [`patches/0001-voz-continua-app-voz.patch`](patches/0001-voz-continua-app-voz.patch), aplicado sobre `SimonSchubert/omalauncher@b0ae6c8c5ba23d95357470bc2c4ba2b6e6f1cead` (2.3.0+).
El mismo cambio, sin el cambio de identidad, está propuesto upstream en [SimonSchubert/omalauncher#641](https://github.com/SimonSchubert/omalauncher/pull/641) (rama `voz-continua` del fork `smasze/omalauncher`). Si upstream lo acepta, se puede volver al APK oficial.

## Versión y descarga

- Release `voz` de este repo: [omalauncher-voz.apk](https://github.com/smasze/omalauncher-voz/releases/download/voz/omalauncher-voz.apk) (con `SHA256SUMS`).
- `versionCode`/`versionName` son los del upstream fijado (hoy 62 / 2.3.0).

## Cómo se compila

`.github/workflows/apk.yml` (manual, `workflow_dispatch`):

1. checkout de `SimonSchubert/omalauncher` en `UPSTREAM_SHA` (fijo, no la punta de main).
2. checkout de este repo en `.voz` y aplica `patches/*.patch` con `patch -p1`.
3. compila `fetch-proot`, `fetch-ghostty-vt` y `fetch-sherpa` como el release upstream, y `:app:assembleFossRelease`.
4. firma con `keystore.properties` armado desde los secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`).
5. publica el release `voz` con el APK y `SHA256SUMS`.

Para actualizar a un Omalauncher más nuevo: cambiar `UPSTREAM_SHA` en el workflow, ajustar el parche si no aplica, correr el workflow. La firma es la misma mientras no se rote la clave, así que el APK nuevo se instala encima del instalado (mismos datos, mismos widgets, mismo Linux).

## Cómo se instala y se conecta con Cortex

1. Descargar el APK y abrirlo en el teléfono; si Play Protect lo bloquea: **Más detalles → Instalar de todos modos**.
2. En "Omalauncher voz": Ajustes → Linux → instalar Linux (proot nuevo; no comparte el del Omalauncher de Play).
3. En su Terminal: correr [`movil/configurar-proot-voz.sh`](https://github.com/smasze/cortex/blob/main/movil/configurar-proot-voz.sh) del repo Cortex. Deja el wrapper `pi`, el agente preferido `pi` y, si falta, una clave ssh que después se autoriza en `hermes-vps` (`~/.ssh/authorized_keys`). Ver [`movil/LEEME.md`](https://github.com/smasze/cortex/blob/main/movil/LEEME.md).
4. La voz corre Pi en modo RPC en `hermes-vps` con el perfil personal de Cortex (núcleo, memoria, MCP, gate), a través de [`scripts/pi-voz-rpc.sh`](https://github.com/smasze/cortex/blob/main/scripts/pi-voz-rpc.sh) por ssh (`movil/pi-voz`). El modelo y el esfuerzo los elige `/voz` en Telegram (cortex-mux); se leen al abrir cada sesión de voz.
5. Ajuste útil: en la pantalla de voz, engranaje ⚙ → **enviar tras una pausa** → **2 s** (de fábrica está en "no", que son 30 s tras la última palabra).
6. Para dejarla como único launcher: copiar `style` y `widgets` del proot viejo si hacían falta, pasar **Aplicación de inicio** y **Asistente digital** a Omalauncher voz en Android, y recién entonces desinstalar el Omalauncher de Play.

Detalle completo del diseño, decisiones, pruebas y pendientes: [`odd/tasks/voz-continua.md`](https://github.com/smasze/cortex/blob/main/odd/tasks/voz-continua.md) del repo Cortex.

## Relación con otros repos

- [smasze/cortex](https://github.com/smasze/cortex): el agente (Telegram + Pi en `hermes-vps`), el puente `movil/pi-voz` + `scripts/pi-voz-rpc.sh`, el comando `/voz` en `mux/` y la spec `odd/tasks/voz-continua.md`.
- [smasze/omalauncher](https://github.com/smasze/omalauncher): fork de upstream con las ramas `voz-continua` (PR #641) y `voz-apk` (primer build; este repo lo reemplaza como build canónico).
- [SimonSchubert/omalauncher](https://github.com/SimonSchubert/omalauncher): upstream MIT (licencia en `LICENSE`).

## Límites

- No se actualiza solo desde Play; una versión nueva de Omalauncher llega cuando se actualiza `UPSTREAM_SHA` y se corre el workflow.
- Firma distinta a la de Play: no se instala encima del Omalauncher oficial; son apps distintas (para volver, desinstalar esta e instalar el oficial).
- El modo continuo no tiene interruptor: en esta app las pantallas de voz y asistente escuchan siempre de nuevo tras la respuesta.
