# Журнал прогресса и Handoff (`drone-sim-core`)

## Текущее состояние (Handoff)
- **Статус**: `In Progress`
- **Текущая фаза / шаг**: `Фаза 1 / Шаг 1 завершён; переход к Шагу 2 (uav_interfaces, #13)`
- **Последнее обновление**: `2026-12-27`
- **Режим Git**: `Существующий GitHub-репозиторий (SWAGA-AIR/drone-sim-core, ветка chore/9-docker-setup от main)`
- **Изоляция выполнения**: `Standard (выкл.)`
- **Точный следующий шаг**: Перейти к Шагу 2: реализовать пакет интерфейсов `uav_interfaces` ([#13](https://github.com/SWAGA-AIR/drone-sim-core/issues/13)) по `docs/SPEC.md` (R4) и `docs/PLAN.md`.

## Выполненные чекпойнты
- [x] Тихий аудит воркспейса выполнен (`README.md`, `origin/main` = `SWAGA-AIR/drone-sim-core`, macOS `arm64`, установлены `docker` и `gh`)
- [x] Discovery-интервью завершено (Pragmatic tests, существующий GitHub-репо, Standard isolation, документация в `docs/`)
- [x] Созданы черновики `AGENTS.md`, `docs/SPEC.md`, `docs/PLAN.md`, `docs/PROGRESS.md`
- [x] Получено явное одобрение пользователя (Hard Approval Gate)
- [x] Локальный коммит утверждённых kickoff-документов (`bb42d4b`)
- [x] Синхронизация `[BACKLOG]` (`#1`–`#6`) и `[NOW]` (Шаги 1–7: `#9`, `#13`, `#10`, `#12`, `#7`, `#11`, `#8`) с GitHub Issues и канбан-доской [SWAGA-AIR Project #1](https://github.com/orgs/SWAGA-AIR/projects/1)
- [x] Шаг 1: Гигиена репозитория и кроссплатформенный Docker-каркас ([#9](https://github.com/SWAGA-AIR/drone-sim-core/issues/9)) — сборка `docker compose build` и smoke-проверка образа `drone-sim-core:jazzy-harmonic` на Windows `amd64` пройдены (`OK`, код выхода `0`)
  - Окружение Windows `amd64`: Docker Engine `29.10.2` (`linux/amd64`), Docker Compose `v5.8.1`; `git ls-files --eol` = `i/lf w/lf` (без `CR`), `docker/entrypoint.sh` = `100755`, в `docker/Dockerfile` нет хардкода архитектуры.
  - Валидация и сборка: `docker compose config` (CPU и override `docker-compose.nvidia.yml`) = код `0`; `docker compose --progress=plain build` = код `0` (PX4 SITL `v1.16.0`, `1092/1092` целей).
  - Smoke-проверка (`ENABLE_NOVNC=0`): `ROS_DISTRO=jazzy` + `ros2 pkg prefix` (`/opt/ros/jazzy` для `rclpy`, `ros_gz_bridge`, `foxglove_bridge`, `cv_bridge`, `rmw_cyclonedds_cpp`; `ros2 --version` не поддерживается `ros2cli` в Jazzy), `Gazebo Sim 8.16.0`, `mavsdk` (`/usr/local/lib/python3.12/dist-packages/mavsdk/__init__.py`), `yaml`, `cv_bridge`, `numpy 1.26.4`, `pandas 2.3.3`, `ruff 0.17.8`, `pytest 7.4.4`, исполняемый `/opt/PX4-Autopilot/build/px4_sitl_default/bin/px4`, утилиты noVNC (`pgrep`, `Xvfb`, `x11vnc`, `fluxbox`, `websockify`) → `OK`, код `0`.

## Журнал решений (Mini-ADR)
| Дата | Решение | Обоснование | Рассмотренные альтернативы |
| :--- | :--- | :--- | :--- |
| `2026-12-27` | Стек: Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic + PX4 SITL в Docker | Актуальная LTS-пара с нативным `ros_gz_bridge`, единая среда для команды из 3 человек | Ubuntu 22.04 + Humble; нативная установка без Docker |
| `2026-12-27` | Кроссплатформенность: multi-arch `Dockerfile` (`linux/amd64` + `linux/arm64`), noVNC / Foxglove Bridge, `docker-compose.yml` (CPU) + `docker-compose.nvidia.yml` (GPU), `.gitattributes` (LF) | Команда работает на Windows/WSL2 (`amd64`) и macOS (`arm64`); единая визуализация без X11 и защита от CRLF | Hardcoded `amd64`, X11 forwarding |
| `2026-12-27` | `uav_control` на Python (`rclpy` + `mavsdk`); в `[NOW]` — `x500_mono_cam` + штатный PX4 EKF2 | Минимальный риск к предзащите (30%), при этом `mavsdk_server` работает на C++; VIO и кастомная рама в `[BACKLOG]` | C++ (`rclcpp` + MAVSDK-C++); кастомная рама и VIO сразу в `[NOW]` |
| `2026-12-27` | В `ControlCommand.msg` обязательны `std_msgs/Header` и `yaw_rate`; в ROS 2 — ENU/FLU (`REP-103`), конвертация в NED/FRD внутри `uav_control` | `Header` нужен для замера latency и watchdog; `yaw_rate` нужен для `VELOCITY_BODY` (CV/IBVS и SNN) | Команды без timestamp / без `yaw_rate` |
| `2026-12-27` | Политика тестирования: `Pragmatic tests` (`pytest` / `colcon test` + `ruff` + smoke-полёт) | Баланс скорости к предзащите и защиты критической логики (оси, safety, контракты) от регрессий | Strict TDD; No tests |
| `2026-12-27` | Изоляция выполнения: `Standard (выкл.)` | Явный выбор пользователя для работы в обычном workspace и ветках Git | Sandbox + Git worktrees; только worktrees; только sandbox |
| `2026-12-27` | Размещение документации: `AGENTS.md` в корне, остальные документы в `docs/` | Держит корень репозитория чистым рядом с `ros2_ws/`, `docker/` и `scripts/` | Все 4 файла в корне |
| `2026-12-27` | Синхронизация `[BACKLOG]` с GitHub Issues и канбан-доской через `gh` CLI с дописыванием `#N` в `docs/PLAN.md` | Единый трекинг бэклога для команды из 3 человек без ручного дублирования | Ручное ведение только в `docs/PLAN.md` |
| `2026-12-27` | `use_sim_time: true` для всех узлов; watchdog в `safety.py` строго по ROS-часам (`get_clock().now()`) | Защита от ложных срабатываний таймаута при `RTF < 1.0` на CPU (например, на macOS `arm64`) | Системное время (`time.time()` / `time.monotonic()`) |
| `2026-12-27` | Pre-stream начального setpoint внутри `SetOffboard.srv` в `uav_control` | Обязательное требование PX4 перед `offboard.start()`; внешним узлам и автопилотам не нужно дублировать логику | Pre-stream на стороне вызывающего узла |
| `2026-12-27` | Единый конфиг координат ворот `ros2_ws/src/uav_sim/config/gates.yaml` | Один источник правды для `uav_sim`, `dummy_flight` и `uav_benchmark` без рассинхрона координат | Захардкоженные точки в каждом пакете |
| `2026-12-27` | Канбан-доска бэклога: GitHub Project `#1` (`SWAGA-AIR`, `https://github.com/orgs/SWAGA-AIR/projects/1`) | Указана пользователем для синхронизации `B1`–`B6` | Новый проект |

## Ловушки и уроки (Pitfalls)
- **Кроссплатформенность `amd64` vs `arm64`**: при сборке PX4 SITL и Gazebo Harmonic нужно внимательно проверять доступность бинарных пакетов и сборочных флагов для обеих архитектур (без жёстких ссылок на `x86_64`/`amd64`).
- **Windows CRLF**: без `.gitattributes` (`eol=lf`) bash/python-скрипты и entrypoint, закоммиченные из Windows, будут падать внутри Linux-контейнера.
- **Системы координат**: рассинхрон ROS 2 `ENU / FLU` и PX4/MAVSDK `NED / FRD` — частая причина опасного поведения дрона; всю конвертацию держать строго в `uav_control/transforms.py` с юнит-тестами.
- **Доступ `gh` / `docker` в песочнице терминала**: при первичном аудите конфиги `~/.docker/config.json` и `~/.config/gh/config.yml` были недоступны в стандартном sandbox-режиме; для команд `docker build` / `gh` может потребоваться подтверждение пользователя.
- **Конфликт `pandas`/`numpy` в `PX4-Autopilot/Tools/setup/ubuntu.sh`**: незафиксированная зависимость `pandas>=0.21` в `requirements.txt` подтягивала `pandas 3.x` и `numpy 2.x`, что падало при попытке удалить системный Debian-пакет `numpy 1.26.4` (нужен `ros-jazzy-cv-bridge`). Решено без добавления новых зависимостей через временный `PIP_CONSTRAINT` (`numpy<2`, `pandas<3`) на время запуска `ubuntu.sh`.
- **Неглубокий клон сабмодуля NuttX и `px_update_git_header.py`**: при `--shallow-submodules` у `platforms/nuttx/NuttX/nuttx` отсутствуют теги `nuttx-*`, из-за чего падала генерация `build_git_version.h`. Поскольку для POSIX SITL (`--no-nuttx`) NuttX не используется, перед сборкой выполняется `git -C /opt/PX4-Autopilot submodule deinit -f platforms/nuttx/NuttX/nuttx` (без правки исходников PX4).
- **`ros2 --version` в ROS 2 Jazzy**: `ros2cli` не имеет флага `--version` (возвращает код `2`); для проверки ROS 2 в smoke-скриптах использовать `test "$ROS_DISTRO" = "jazzy"` и `ros2 pkg prefix rclpy`.

## Блокеры и открытые вопросы
- Активных блокеров нет. (Сборка и smoke-проверка образа подтверждены на Windows `amd64`; при переключении на macOS `arm64` рекомендуется дополнительно прогнать `docker compose build` на `arm64`.)
