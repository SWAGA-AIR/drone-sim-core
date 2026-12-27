# syntax=docker/dockerfile:1
FROM ros:jazzy-ros-base

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=en_US.UTF-8 \
    LC_ALL=en_US.UTF-8 \
    ROS_DISTRO=jazzy \
    PIP_BREAK_SYSTEM_PACKAGES=1

ARG PX4_VERSION=v1.16.0

# Base tools, locales, headless OpenGL (Mesa), and noVNC desktop stack
RUN apt-get update && apt-get install -y --no-install-recommends \
    locales \
    sudo \
    git \
    curl \
    wget \
    gnupg \
    lsb-release \
    ca-certificates \
    build-essential \
    cmake \
    ninja-build \
    python3-pip \
    python3-dev \
    python3-colcon-common-extensions \
    python3-pytest \
    libgl1-mesa-dri \
    libglx-mesa0 \
    libegl1 \
    mesa-utils \
    xvfb \
    x11vnc \
    novnc \
    websockify \
    fluxbox \
    && locale-gen en_US en_US.UTF-8 \
    && rm -rf /var/lib/apt/lists/*

# Gazebo Harmonic repository (uses dpkg --print-architecture for multi-arch support)
RUN wget -qO /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg \
    https://packages.osrfoundation.org/gazebo.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" \
    > /etc/apt/sources.list.d/gazebo-stable.list \
    && apt-get update && apt-get install -y --no-install-recommends \
    gz-harmonic \
    ros-jazzy-ros-gz \
    ros-jazzy-foxglove-bridge \
    ros-jazzy-cv-bridge \
    ros-jazzy-rmw-cyclonedds-cpp \
    && rm -rf /var/lib/apt/lists/*

# Python dependencies for uav_control, testing, and linting
RUN python3 -m pip install --no-cache-dir \
    mavsdk \
    ruff \
    pytest \
    pyyaml

# PX4 SITL (clone and prebuild without installing conflicting sim tools)
RUN git clone --depth 1 --branch "${PX4_VERSION}" --recursive --shallow-submodules \
    https://github.com/PX4/PX4-Autopilot.git /opt/PX4-Autopilot \
    && git -C /opt/PX4-Autopilot submodule deinit -f platforms/nuttx/NuttX/nuttx \
    && printf 'numpy<2\npandas<3\n' > /tmp/px4-pip-constraints.txt \
    && PIP_CONSTRAINT=/tmp/px4-pip-constraints.txt bash /opt/PX4-Autopilot/Tools/setup/ubuntu.sh --no-nuttx --no-sim-tools \
    && rm -f /tmp/px4-pip-constraints.txt \
    && cd /opt/PX4-Autopilot \
    && DONT_RUN=1 make px4_sitl_default \
    && test -x /opt/PX4-Autopilot/build/px4_sitl_default/bin/px4 \
    && rm -rf /var/lib/apt/lists/*

COPY docker/entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh \
    && echo "source /opt/ros/jazzy/setup.bash" >> /root/.bashrc \
    && echo "if [ -f /workspace/ros2_ws/install/setup.bash ]; then source /workspace/ros2_ws/install/setup.bash; fi" >> /root/.bashrc

ENV PX4_DIR=/opt/PX4-Autopilot \
    GZ_SIM_RESOURCE_PATH=/opt/PX4-Autopilot/Tools/simulation/gz/models:/opt/PX4-Autopilot/Tools/simulation/gz/worlds

WORKDIR /workspace

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["bash"]
