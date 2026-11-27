# Plan de reorganización — Caddy AI2

Estado: 2026-11-09. Sustituye a `PLAN_robot_real.md` y `PLAN_sim_nav2.md` de `caddy_ai2_ros2_conventions`
(de junio, desfasados: hablan de Nav2 y de Gazebo como simulador principal).

## 1. Decisiones tomadas

| Tema | Decisión |
|---|---|
| Estructura | Repo paraguas `caddy_ai2` → submódulos `sim/` y `robot/`; cada uno agrupa sus paquetes. Un repo por paquete. |
| Simulador | **MVSim** es el principal. **Gazebo se descontinúa por ahora** (se mantiene el código, sin evolucionar). |
| Navegación | **EasyNav** (A* sobre NavMap + Regulated Pure Pursuit), no Nav2. |
| Cámaras | 2 ZED 2i, dos disposiciones (A: dos delanteras; B: delantera y trasera). Verificadas en MVSim; ya en `jazzy`. |
| Descripción | Fuente única `caddy_ai2_ros2_description/bringup/config/robot_params.yaml` (+ `sensor_params.yaml` por sensor, Jinja2), compartida por sim y robot. |
| Nombres | Prefijo `caddy_ai2_ros2_`; el nombre del paquete = nombre del repo. Licencia CC BY 4.0 por defecto. |
| Material histórico | `caddy_ai2_extras` (privado), sin mantenimiento. `ros1_caddy_ai2_robotnik_sensors` se conserva. Los forks de Robotnik se eliminaron. |

## 2. Hecho

- [x] Trabajo pendiente de los workspaces antiguos subido; workspaces antiguos borrados.
- [x] `caddy_ai2_ros2_sensors_navsat_generic` con repo propio (privado).
- [x] `caddy_ai2_extras` con el sketch del tacómetro.
- [x] Rama `feat/zed-2i-cameras` fusionada en `jazzy` (`description`, `gazebo_simulation`, `sim`).
- [x] Vídeos de las dos disposiciones en MVSim (laboratorio UPV).
- [x] Paquete SICK renombrado a `caddy_ai2_ros2_sensors_sick_lms_291` y referencias actualizadas.
- [x] `robot`: nombres corregidos y `.repos` completo (11 repos).
- [x] Punteros de `sim` y del paraguas actualizados.
- [x] `robot` dividido en `caddy_ai2_ros2_robot_lowlevel` (LattePanda) y `caddy_ai2_ros2_robot_perception` (Jetson), ambos privados y compilando desde un clon limpio; `robot` es ahora su paraguas.

## 3. Estado de los paquetes

| Paquete | Sim | Robot | Pendiente |
|---|---|---|---|
| `description` | ✓ | ✓ | URDF/SDF del robot real (fase B), mover meshes duplicados de `mvsim_simulation` |
| `bicycle_to_ackermann_{steering,traction}_adapter` | ✓ | ✓ | Metadatos (`description`, `license`) |
| `robot_description_publisher` | ✓ | ✓ | — |
| `control_system_steering_driver` | — | ✓ | Migrar xacro → `URDF.j2`, README, release (ver A.1) |
| `control_system_traction_driver` | — | ✓ | Ídem + TODOs del driver (signo RPM, `prefix`, temporización) (A.2) |
| Sensores SICK, YDLidar, SBG | ✓ | ✓ | Validar IMU NED→ENU en real; SBG da también GPS (desactivar `navsat_generic` en real) |
| `sensors_navsat_generic` | ✗ | ✓ | Decidir si `sim` lo necesita |
| `sensors_rs_helios_5515`, `camera_zed_2i` | ✓ | ✗ | Integrar en `robot_perception` (Jetson, contenedor) |
| `imu_vectornav_vn100` | ✓ | ✓ (perception) | Instalar en la Jetson |
| GPS u-blox | ✗ | ✗ | Comprar (Mouser), crear paquete (Jetson) |
| `localization`, `navigation` | ✓ | ✗ | Integrar en `robot` cuando haya robot real autónomo |
| `automatic_brake_system` | — | ✗ | Revisar en Jazzy, README, release (A.3) |
| `plc_schneider_tm241ce40t` | — | ✗ | Driver + simulador de PLC y luces (A.4) |
| `controllers` | — | ✗ | Revisar qué centraliza (A.5) |
| `siyi_mk15` | — | ✗ | Decidir si forma parte del sistema o es un extra |
| `conventions` | — | — | Reescribir PLAN/TASKS/ARCHITECTURE con esta decisión |
| `common` | — | ✓ | — |
| `control_system_bicycle_controller`, `control_watchdog`, `teleop_radio_esp32_bridge` | — | ✗ | Decidir: integrar o archivar |

## 4. Fases

### Fase A — Preparar los paquetes de hardware

- [ ] **A.1 steering_driver:** `description/hardware.urdf.j2` en lugar de xacro; `bringup/config/` → `config/`; `.gitignore`; README (CiA 402, parámetros, bus CAN); release v1.0.0. La rama `jazzy-dev` tiene tests y calibración EPC: fusionar en `jazzy`.
- [ ] **A.2 traction_driver:** lo mismo (Curtis CAN). TODOs: verificar signo RPM, parámetro `prefix` multi-robot, parámetros de temporización como en steering, nombre del script (`setup_can_trac_drv.sh`).
- [ ] **A.3 automatic_brake_system:** probar en Jazzy / Python 3.12, `.gitignore`, README, release.
- [ ] **A.4 plc_schneider_tm241ce40t:** driver Modbus TCP, simulador de PLC/luces, topics y servicios, panel RViz/rqt, README, release.
- [ ] **A.5 controllers:** documentar qué centraliza; decidir si se funde con los drivers.
- [ ] **A.6 Metadatos:** `description` y `license` en `package.xml` de adaptadores, `gazebo_simulation` y `description`.
- [ ] **Validación hacia adelante:** probar con el bicycle controller en el robot real antes de seguir.

### Fase B — Descripción del robot real

- [ ] URDF para hardware real que extienda el modelo base e inyecte los `hardware.urdf.j2` de steering y traction y los sensores (sin Gazebo).
- [ ] `display.launch.py` con argumento `mode: sim|robot`.
- [x] **Variantes:** no hay variante sin PLC; el vehículo real siempre lleva PLC. Tiene que caber el bicycle controller, el orquestador y el watchdog.

### Fase C — `robot` dividido en dos subrepos (por ordenador)

El vehículo tiene dos ordenadores, así que `robot` deja de ser un único workspace y pasa a ser un paraguas con dos subrepos:

| Subrepo (nombre propuesto) | Ordenador | Contenido |
|---|---|---|
| `caddy_ai2_ros2_robot_lowlevel` | **LattePanda Alpha** (control de bajo nivel) | `steering_driver`, `traction_driver`, SICK LMS 291, PLC Schneider, SBG IG-500N (IMU), `common`, adaptadores bicycle→ackermann, controladores, ABS |
| `caddy_ai2_ros2_robot_perception` (antes previsto `caddy_ai2_ros2_zedbox_sensors`) | **Jetson Orin NX** (percepción, en contenedor Docker) | GPS u-blox propio, lidar 3D (Helios RS-5515), las dos ZED 2i |

- [x] Crear los dos subrepos, cada uno como workspace con submódulos en `src/` (mismo patrón que `sim`), y `caddy_ai2_ros2_robot` pasa a ser el paraguas de ambos.
- [ ] Cada subrepo con su `robot.launch.py` propio y su `package.xml`. El de percepción en un contenedor (imágenes en Docker Hub, `racarla96`).
- [x] Nuevo paquete `caddy_ai2_ros2_sensors_gps_ublox` (repo creado 18-nov-2026, submódulo de `perception`): config, udev, launch y URDF sobre el driver apt `ublox_gps`. Receptor **secundario** (el principal es el SBG). **Probado en la ZED Box (18-nov-2026):** el receptor es un NEO-M8P-2 con firmware HPG 1.40 REF (base RTK; el driver exige `tmode3: 0`), el nodo lo configura y publica `ublox/fix` a 5,00 Hz, `/dev/ublox` por udev. Falta cielo abierto para ver fix.
- [x] **Posición/GPS:** hay **tres fuentes** que conviven, cada una con su topic: el GPS del SBG IG-500N (LattePanda), el u-blox (Jetson) y el GNSS integrado de la **ZED Box** (la Jetson Orin NX es una ZED Box de Stereolabs). Qué fuente(s) entran en el EKF de `localization` se decide al probarlas en el vehículo. `navsat_generic` (solo simulación) queda desactivado en real.
- [x] **Red:** los dos ordenadores están en la misma red, así que no hace falta zenoh: mismo `ROS_DOMAIN_ID` y descubrimiento DDS. Pendiente: fijar el RMW y la interfaz de red (por ejemplo CycloneDDS con `NetworkInterface` explícita), limitar qué información cruza entre los dos equipos (los topics pesados, nube Helios e imágenes ZED, no tienen por qué salir de la Jetson salvo los que consuma el LattePanda), que los topics pesados (nube Helios, imágenes ZED) no saturen el enlace, y **sincronizar la hora** entre los dos equipos (chrony), imprescindible para TF y fusión de sensores.
- [ ] `robot_description` único: el URDF del robot real se renderiza igual en ambos ordenadores; el reparto es fijo por rol, sin campo `host`: **percepción corre solo en la Jetson** (Helios, VN-100, ZED, u-blox) y el **LattePanda es solo control de bajo nivel** (drivers, SICK, SBG, PLC). Cada subrepo lanza lo suyo; `robot_params.yaml` describe todos los sensores.
- [x] Migrar de `.repos` a submódulos (hecho en ambos subrepos).
- [ ] `controllers.yaml.j2` unificado y calibración de dirección en un fichero dedicado (solo LattePanda).
- [ ] Mover configuración de controladores de los drivers a `lowlevel` y `sim`; eliminar `bringup/` y `description/urdf/` standalone de los drivers.

### Fase D — Simulación (MVSim)

- [ ] Decidir si `sim` incluye `navsat_generic`.
- [ ] Alinear el chasis visual (offset) y centralizar la corrección en `description`.
- [ ] Parámetros físicos reales: centro de gravedad, masa, distribución de pesos; medir poses reales de las ZED.
- [ ] Paridad sim ↔ robot: mismos topics y frames; smoke test (publicar referencia, comprobar `joint_states`).
- [ ] Arreglar EasyNav en Gazebo: **aparcado** con la descontinuación.

### Fase E — Jetson Orin NX y sensores de percepción

- [x] ~~Actualizar el SO de la **ZED Box Orin NX** a **Ubuntu 24.04** con ROS 2 Jazzy~~ (hecho; nativo, sin contenedor). Antes, copia de seguridad de la configuración actual (ZED SDK, calibraciones de las cámaras y ajustes del GNSS integrado) y después comprobar que el GNSS sigue funcionando.
- [ ] Instalar drivers y paquetes ROS 2 de: **Robosense Helios 5515 (RS-H32F70)** (lidar 3D), **VectorNav VN-100** (IMU) y **ZED 2i** (dos cámaras). El VN-100 va en la Jetson (`robot_perception`).
  - [x] **Helios 5515:** compila en la ZED Box (aarch64, Ubuntu 24.04, Jazzy nativo, ~1 min) y recibe del LiDAR real (IP fija `192.168.1.102/24` en `enP8p1s0`). Nube de 57 600 puntos, `frame_id` correcto, **10,00 Hz con suscriptor `reliable`**; CPU del driver ~40 % de un núcleo. Probado con `test.launch.py` (driver + RViz + `cloud_rate_monitor`).
  - [ ] **Aviso para los consumidores de la nube:** un suscriptor `best_effort` (p. ej. `SensorDataQoS`) recibe solo 6-7 Hz por pérdida en DDS con nubes de este tamaño. Usar `reliable` o ajustar Fast DDS; repetir la medida entre ZED Box y LattePanda (ligado al RMW y la red de arriba).
  - [x] **VN-100:** funciona en la ZED Box (VN-100T-CR, FW 3.1.0.0) por `/dev/vn100` (regla udev), a **921600 baudios y 200 Hz** (con `asyncMode` de ambos puertos el sensor rechazaba >20 Hz con `InsufficientBaudRate`). Driver cambiado de `dawonn/vectornav` a **Robotnik `jazzy-devel`** (fork `racarla96/vectornav@robotnik-jazzy-devel`): mismos 200 Hz, 6,2 % de CPU frente a 24,6 %, un solo nodo. Topics sin cambios (`vectornav/imu`, `magnetic`, `pressure`, `temperature`).
  - [x] **Ejes de la IMU:** el driver anterior publicaba el cuerpo como RFU (x derecha), que no es REP-103. Nuevo parámetro `frame_convention`: `rep103` (mundo ENU, cuerpo FLU; **por defecto**, coincide con la simulación), `enu_rfu` (= salida anterior), `nwu`, `ned`. Pendiente: mover la IMU para comprobar signos y sentido de giro, medir la pose de montaje y decidir si EKF usa `rep103`.
  - [x] **Herramientas del Helios** (repo del Helios, en `main`): `test.launch.py` (driver + RViz solo con la nube + monitor; `existing_driver:=restart|reuse|abort` para no dejar dos drivers peleando por el puerto 6699), `cloud_rate_monitor` (suscriptor C++ que mide Hz, huecos y latencia; `ros2 topic hz` engaña con nubes de ~920 KB) y `stop_helios.sh` (el driver ignora `SIGTERM` y lo lanzado en segundo plano ignora `SIGINT`, así que `pkill` y `Ctrl-C` no bastan).
  - [x] Notas opcionales del VN-100 (manual UM001, firmware 2.0.0.0; el sensor es 3.1.0.0) en `docs/VN100_notas_manual.md` del repo de la IMU. El PDF no está en el repo (público, © VectorNav). Idea no implementada: 400 Hz pidiendo menos campos.
  - [x] **ZED 2i (una cámara):** ZED SDK **5.5.1** instalado nativo; wrapper **`v5.5.0`** compilado en `~/ws_zed` (el submódulo del repo de la cámara está fijado a esa etiqueta, no a `master` 5.6.0-dev). Con la cámara en USB 3 (5000 Mb/s) abre y descarga la calibración. Medido: imagen 58 Hz (1280×720), profundidad 56 Hz (`NEURAL_LIGHT`), IMU 100 Hz, nube 10 Hz (114 688 puntos; es el `point_cloud_freq: 10` por defecto); el wrapper usa 175 % de un núcleo y la GPU un 22 %. Gotcha: si enlaza a 480 Mb/s, **girar el conector USB-C**. La primera apertura optimiza el modelo de profundidad (~6 min, una vez).
  - [ ] **ZED: pendiente de organización (decidir otro día).** Hay que reconciliar el wrapper real con nuestra descripción:
    - `zed_2i.launch.py` usa `publish_urdf:=false` y con eso el nodo se queda parado en `Waiting for valid static transformations` (no publica ni la IMU). Decidir: que el wrapper publique su propio árbol de frames (`publish_urdf:=true`), o dárselo desde nuestro URDF con los nombres que él espera.
    - Los topics reales son `/<ns>/zed_node/rgb/color/rect/image` (no `left/color/rect/image`) y el `frame_id` de la imagen es `zed_left_camera_frame_optical` (no `<frame_id>_optical`): corregir README, bridge de simulación y launch para que sim y real coincidan.
    - Segunda cámara: la tiene un compañero. Con dos, `serial_number` distinto en cada lanzamiento y medir la pose en la barra; la comparación de disposiciones A/B en hardware depende de ello.
  - [x] **chrony probado (18-nov-2026) entre el PC de desarrollo y la ZED Box** por el enlace USB (`192.168.55.100` ↔ `192.168.55.1`): el PC (chrony, `allow 192.168.55.0/24`, `local stratum 10`) hace de servidor y la Jetson lo usa como fuente preferida (`server 192.168.55.100 iburst prefer minpoll 1 maxpoll 4` en `/etc/chrony/conf.d/caddy.conf`). Resultado: offset −0,11 ms, retardo 0,27 ms, error del reloj de sistema despreciable. En el PC, chrony sustituye a `systemd-timesyncd`. Se mide con `chronyc sources` y `chronyc tracking` en la Jetson.
  - [ ] **Adaptar chrony a la red del coche:** hay que decidir cuál de los dos ordenadores es la referencia (probablemente el LattePanda), poner su IP en la Jetson en lugar de `192.168.55.100`, y comprobar el offset por el enlace real (WiFi/Ethernet, más retardo que el USB). Sin internet en el coche, la referencia se sirve con `local stratum 10`: los dos equipos coinciden entre sí, pero la hora no está ligada a la real. Pendiente también `ROS_DOMAIN_ID` entre los dos.
  - Acceso a la ZED Box: WiFi UPVNET (perfil creado, autoconexión) y `192.168.55.1` por USB. Tailscale **descartado**: no hace falta.
  - [ ] **Siguiente (propuesto):** (1) `perception.launch.py` con Helios + VN-100 + `robot_description` (sin campo `host`: percepción es solo de la Jetson) dejando un hueco para la ZED; (2) RMW/interfaz y QoS `reliable` de la nube entre los dos ordenadores (chrony ya probado, falta adaptarlo a la red del coche); (3) udev del resto de dispositivos serie (en la ZED Box hay un u-blox en `ttyACM0` y dos FTDI `FT230X` sin identificar) y arranque automático con systemd; (4) ~~paquete del u-blox~~ hecho (secundario; el principal es el SBG). Mover la IMU para comprobar ejes y medir las poses de montaje del Helios y la IMU.
  - [ ] **GPS u-blox adicional (16-nov-2026):** conectado a la ZED Box y reconocido: u-blox M8 (`UBX-M8030`, FW 3.01, USB `1546:01a8`) en `/dev/ttyACM1`, emite NMEA a ~450 B/s. **Sin fix todavía** (0 satélites en GPS/GLONASS/Galileo): sin vista de cielo. El GNSS integrado de la ZED Box (`1546:01a9`, `/dev/ttyACM0`) también estaba en 0 satélites. Es un receptor **adicional** al integrado, así que hay tres orígenes de posición (SBG, este u-blox y el de la ZED). Los dispositivos `ttyACMx` cambian de número según el orden de arranque: hace falta regla udev por `idProduct` (`01a8` adicional, `01a9` integrado; necesita `sudo`).
    - Retomar: sacar la antena a cielo abierto, esperar unos minutos y leer `GGA` (calidad ≥ 1 y satélites > 0) con `timeout 5 cat /dev/ttyACM1`. Luego regla udev y paquete `caddy_ai2_ros2_sensors_gps_ublox` (driver NMEA o UBX). Ojo: `ttyACM0` lo usa el wrapper de la ZED (recibe comandos NMEA), no abrirlo con otro programa a la vez.
  - **Cómo retomar la ZED Box:** `ssh user@192.168.55.1` (USB; la clave de este PC ya está copiada) o por WiFi UPVNET. `sudo` pide la contraseña de `user`, así que lo que la necesite lo ejecuta Rafa con `! ssh -t user@192.168.55.1 "sudo ..."`. Lo lanzado en segundo plano por SSH ignora `SIGINT`/`SIGTERM`: parar con `stop_helios.sh` o `kill -9`. `pkill -f` dentro de `ssh` mata su propia sesión; usar un script. Con el LiDAR: `192.168.1.102/24` fija en `enP8p1s0` (LiDAR en `192.168.1.200`).
  - Limpieza pendiente en la ZED Box: workspaces de prueba `~/ws_perception`, `~/ws_robotnik`, `~/ws_vn_final` y los scripts sueltos en `~`.
- [ ] Instalación nativa de Jazzy en Ubuntu 24.04 (el contenedor Docker queda como alternativa si algún driver no lo permite).
- [ ] **Demo de las cámaras en la simulación** (cuando estén integradas en la simulación del laboratorio) y, a partir de ella, planificar cómo montarlas en el vehículo real (disposición A o B, medidas de la barra).
- [ ] Reconciliar los frames ópticos del wrapper real con los `<frame_id>_optical` del URDF.
- [ ] Probar `zed_2i.launch.py` con `serial_number` en las dos cámaras.
- [ ] **Hokuyo YVT-X002 (LiDAR 3D, VSSP 1.1).** Paquete `caddy_ai2_ros2_sensors_hokuyo_yvt_x002` (submódulo de `perception`) con el fork `racarla96/hokuyo3d` (rama `ros2-jazzy`), port a ROS 2 de `at-wat/hokuyo3d` (27-nov-2026).
  - [x] Driver lanzado solo en la ZED Box: nube 20 Hz (~45k puntos/s), IMU 1000 Hz, magnetómetro 100 Hz. Sensor en `192.168.0.10`; la Jetson tiene además `192.168.0.100/24` en `enP8p1s0`.
  - [ ] Ver publicar `hokuyo.launch.py` del paquete (compila; al probarlo el sensor dio `System fault (8)`). Antes se vieron `fault (32)` y `boot failed (32)`; causa desconocida, revisar alimentación.
  - [ ] Cambiar la IP (objetivo `10.10.10.x`): sin método documentado; herramienta IP_Discovery y especificación (miembros de Hokuyo) o su soporte. No se ha enviado ningún comando de escritura de red.
  - [ ] Calibrar la IMU (escalas de prototipo), contrastar distancias, ver en RViz, probar SIGTERM, y Helios + Hokuyo a la vez con switch.
- [ ] **Idea, sin decidir (solo un pensamiento):** comprobar que, sin suscriptores en el otro PC, la nube del Helios no cruza la red entre los dos ordenadores (DDS solo envía a suscriptores con match; el descubrimiento sí viaja siempre). Test: bytes por la interfaz de la Jetson sin suscriptor, con uno `reliable` (~9 MB/s) y tras cerrarlo. Filtrar de verdad por topic exigiría dominios separados con `domain_bridge`/`zenoh-bridge` con lista de topics.
- [ ] **Compra en Mouser:** GPS u-blox y lo que haga falta de paso (antena, cable, conversor serie/USB, alimentación; revisar lista tras elegir el modelo).

### Fase F — Seguridad y puesta en marcha

- [ ] Parada de emergencia (`/e_stop`) y estado seguro al perder el CAN.
- [ ] `scripts/check_hardware.sh` (CAN, IMU, LiDAR); procedimiento de arranque; sudoers para CAN; evaluar RT-PREEMPT.

### Fase G — Validación en el robot

- [ ] `ros2 control list_hardware_interfaces` / `list_controllers` correctos; `/joint_states`, `/imu`, scans y TF completos.
- [ ] Avance recto con referencia 0,3 m/s; el ABS responde al obstáculo.

### Fase H — Documentación y gobierno

- [ ] Reescribir `conventions` (PLAN, TASKS, ARCHITECTURE) para reflejar MVSim + EasyNav; marcar los antiguos como obsoletos.
- [ ] Renombrar el paquete de navegación si procede (`caddy_ai2_ros2_navigation` ya usa EasyNav; basta documentarlo).
- [ ] README de `description` para multirepo.
- [ ] Release v1.0.0 de cada paquete al estabilizarse; issues del proyecto 7 apuntando a cada repo.

## 5. Orden propuesto

```
Compilar y probar todo (sim + robot)          ← siguiente paso
        ↓
A.6 metadatos  ‖  A.1/A.2 drivers  ‖  A.3/A.4/A.5
        ↓
Validación HW (bicycle controller)
        ↓
B (URDF robot real) → C (robot en dos subrepos: lowlevel + perception) → G (validación)
        ↓
D, E, F, H en paralelo según haya hardware disponible
```

## 6. Decisiones abiertas

1. ~~Submódulos o `.repos` en `robot`~~: resuelto, submódulos.
2. ~~Variante con/sin PLC~~: resuelto, siempre con PLC.
3. ¿`siyi_mk15`, `control_watchdog`, `teleop_radio_esp32_bridge` y `control_system_bicycle_controller` entran en el sistema o se archivan?
4. ¿`sim` incluye `navsat_generic`?
5. ¿`caddy_ai2_ros2_navigation` y `localization` entran también en `robot`?
