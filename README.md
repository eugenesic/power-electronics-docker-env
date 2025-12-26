# Power Electronics Development Environment

**Author:** Evgen (@eugenesic on GitHub)  
**Date:** December 2025

Portable Docker-based environment for power electronics, EMC simulations, battery management systems (BMS), and STM32 development.

## Features

- **Python 3.11** with key scientific libraries: NumPy, SciPy, Pandas, Matplotlib, SymPy, NetworkX
- **PyTorch** (CPU version) for machine learning applications in power electronics
- **PySpice + NgSpice** for circuit simulation and automated analysis
- **gcc-arm-none-eabi** toolchain for STM32 bare-metal or HAL projects
- **Minimal and reproducible** setup using micromamba (lightweight conda alternative)
- One-command launch with automatic environment activation

## Quick Start (WSL2 / Linux / macOS)

```bash
# Clone the repo
git clone https://github.com/yourusername/power-electronics-docker-env.git
cd power-electronics-docker-env

# Build the image (first time ~10-15 min)
docker build -t emc-env .

# Create alias for easy launch (add to ~/.bashrc or ~/.zshrc)
alias emc='docker run -it --rm -v "$(pwd)":/workspace -w /workspace emc-env'

# Reload shell
source ~/.bashrc

# Go to your project directory and launch
cd ~/projects/my-project
emc
```

You will get an interactive bash session with `(base)` prompt and all tools ready.

## Usage Examples

```bash
# Inside the container
python -c "import PySpice, torch, numpy; print('All libraries ready')"

# Run SPICE simulation
python my_circuit_simulation.py

# Compile STM32 code
arm-none-eabi-gcc -mcpu=cortex-m4 main.c -o firmware.elf
```

## Dockerfile Explanation

```dockerfile
# Base image with micromamba
FROM mambaorg/micromamba:1.5.10-jammy

# System packages
USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
    git gcc build-essential libgtk-3-dev python3-tk \
    gcc-arm-none-eabi ngspice libngspice0 libngspice0-dev \
    && rm -rf /var/lib/apt/lists/*

# Python packages in base environment
USER $MAMBA_USER
ARG MAMBA_DOCKERFILE_ACTIVATE=1
RUN micromamba install -y -n base \
    -c pytorch -c conda-forge \
    python=3.11 numpy scipy pandas matplotlib sympy networkx \
    pytorch torchvision torchaudio cpuonly \
    && pip install pyspice \
    && micromamba clean -a -y

# Fix cache directories to avoid permission issues
ENV MPLCONFIGDIR=/tmp/matplotlib \
    XDG_CACHE_HOME=/tmp \
    XDG_CONFIG_HOME=/tmp
RUN mkdir -p /tmp/matplotlib /tmp

WORKDIR /workspace
ENTRYPOINT ["/usr/local/bin/_entrypoint.sh"]
CMD ["bash", "-i"]
```

## License

MIT License

---

# Портативная среда разработки для силовой электроники

**Автор:** Evgen (@eugenesic на GitHub)  
**Дата:** Декабрь 2025

Портативная Docker-среда для задач силовой электроники, моделирования ЭМС, систем управления аккумуляторами (BMS) и разработки на STM32.

## Возможности

- **Python 3.11** с основными научными библиотеками: NumPy, SciPy, Pandas, Matplotlib, SymPy, NetworkX
- **PyTorch** (CPU-версия) для применения ML в силовой электронике
- **PySpice + NgSpice** для симуляции цепей и автоматизированного анализа
- **gcc-arm-none-eabi** toolchain для bare-metal или HAL-проектов на STM32
- Минимальная и воспроизводимая установка на базе micromamba

## Быстрый старт (WSL2 / Linux / macOS)

```bash
# Клонируем репозиторий
git clone https://github.com/yourusername/power-electronics-docker-env.git
cd power-electronics-docker-env

# Собираем образ (первый раз ~10–15 мин)
docker build -t emc-env .

# Создаём алиас для удобного запуска (добавить в ~/.bashrc или ~/.zshrc)
alias emc='docker run -it --rm -v "$(pwd)":/workspace -w /workspace emc-env'

# Перезагружаем shell
source ~/.bashrc

# Переходим в директорию проекта и запускаем
cd ~/projects/my-project
emc
```

Получите интерактивный bash с промптом `(base)` и всеми инструментами готовыми к работе.

## Примеры использования

```bash
# Внутри контейнера
python -c "import PySpice, torch, numpy; print('All libraries ready')"

# Запуск симуляции цепи
python my_circuit_simulation.py

# Компиляция кода для STM32
arm-none-eabi-gcc -mcpu=cortex-m4 main.c -o firmware.elf
```

## Объяснение Dockerfile

```dockerfile
# Базовый образ с micromamba
FROM mambaorg/micromamba:1.5.10-jammy

# Системные пакеты
USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
    git gcc build-essential libgtk-3-dev python3-tk \
    gcc-arm-none-eabi ngspice libngspice0 libngspice0-dev \
    && rm -rf /var/lib/apt/lists/*

# Пакеты Python в base-окружении
USER $MAMBA_USER
ARG MAMBA_DOCKERFILE_ACTIVATE=1
RUN micromamba install -y -n base \
    -c pytorch -c conda-forge \
    python=3.11 numpy scipy pandas matplotlib sympy networkx \
    pytorch torchvision torchaudio cpuonly \
    && pip install pyspice \
    && micromamba clean -a -y

# Фикс директорий кэша (избежать проблем с правами)
ENV MPLCONFIGDIR=/tmp/matplotlib \
    XDG_CACHE_HOME=/tmp \
    XDG_CONFIG_HOME=/tmp
RUN mkdir -p /tmp/matplotlib /tmp

WORKDIR /workspace
ENTRYPOINT ["/usr/local/bin/_entrypoint.sh"]
CMD ["bash", "-i"]
```

## Лицензия

MIT License
```
