
# In this unit, you'll install the software required for the Altair emulator

The following list outlines the steps you'll need to complete. Be sure to follow the steps for your computer operating system.

There are two approaches, you can install the bits you require directly on your computer, or you can install using docker. Take the approach that works best for you.

For Docker users go to the [Docker section](#Altair-and-Docker-users), otherwise follow the steps for your operating system.

1. Install Visual Studio Code.
1. Install the required libraries.
1. Clone the Altair emulator repository.
1. Build the Altair emulator project.

## Windows 10 and 11 users

Complete the following steps:

1. If you have not done so already, then install Windows Subsystem for Linux [(WSL2)](https://docs.microsoft.com/windows/wsl/install) and Ubuntu 20.04.
1. Optional, but recommended, install the [Windows Terminal](https://docs.microsoft.com/windows/terminal/install)

## Install the required packages

The Altair project requires the following packages:

1. [libuv1](https://man7.org/linux/man-pages/man3/event.3.html) event loop library.
1. SSL Development.
1. [OSSP uuid](http://www.ossp.org/pkg/lib/uuid/)
1. C compiler and debugging tools.

## Windows Subsystem for Linux users

Follow these steps to install the required packages.

1. Open an WSL Ubuntu Terminal window.
1. Run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1-dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git libi2c-dev
    ```

## Linux desktop users

Follow these steps to install the required packages.

1. Open a Terminal window.
1. Run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1-dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git libi2c-dev
    ```

### macOS users

1. Install Xcode command line tools

    ```bash
    xcode-select --install
    ```

    <!-- https://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/ -->

1. Install [Homebrew](https://brew.sh/)

    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

1. Open a Terminal window.
1. Run the following command to install the required packages.

    ```bash
    brew install libuv openssl ossp-uuid
    ```

## Raspberry Pi users

### Install Raspberry Pi OS

The easiest way to install Raspberry Pi OS is to use the latest version of the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

1. Check which version of Raspberry Pi OS your Raspberry Pi is [compatible](https://www.raspberrypi.com/software/operating-systems/) with.
1. If compatible, then install Raspberry Pi OS 64 bit **no desktop** to maximize memory for the Altair emulator build process.
1. Learn how to use the [Raspberry Pi Imager](https://youtu.be/ntaXWS8Lk34).
1. Select the Raspberry Pi Imager Settings icon to configure the operating system installation, wifi settings and more.

### Connect to your Raspberry Pi

1. From your desktop computer, start an SSH session to your Raspberry Pi.
1. From the SSH session, run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1-dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git libi2c-dev
    ```

### Raspberry Pi Sense HAT support

If you are building the Altair project on a Raspberry Pi with a [Raspberry Pi PI Sense HAT](https://www.raspberrypi.com/products/sense-hat/) then you need to enable the I2C bus.

1. Open a Terminal window
1. Run the following command to start the Raspberry Pi config utility.

    ```bash
    sudo raspi-config
    ```

1. Select **Interface options**
1. Select **I2C**
1. Select **Yes**
1. Press <kbd>ENTER</kbd>
1. Press <kbd>ENTER</kbd>
1. Select **Finish**
1. Press <kbd>ENTER</kbd>

Note. Later, you will learn how to control the brightness of the Pi Sense HAT LED Panel from Azure IoT Central.

### Clone the Altair emulator repository

For Windows users, you must clone the project into the WSL2 filesystem. Not the Windows filesystem.

Run the following commands to clone the Altair8800 emulator repo to your computer.

1. Clone the repo

    ```bash
    git clone https://github.com/gloveboxes/Altair8800.Emulator.UN-X.git Altair8800
    ```

1. Initialize the repo submodules

    ```bash
    cd Altair8800 && git submodule update --init --recursive
    ```

## Build the Altair 8800 emulator from Visual Studio Code

### Install Visual Studio Code

1. Install [Visual Studio Code](https://code.visualstudio.com&azure-portal=true).

You need to pass the IoT Central and derived device key to your application.

1. Open a Terminal command prompt.
    If you are using Windows Subsystem for Linux then open a WSL command prompt.
1. Go to the *Altair8800/AltairHL_emulator* folder
1. Run the following command to open the folder with VS Code.

    ```bash
    code .
    ```

1. Install the following Visual Studio Code extensions:
    - If using WSL, then install the [Visual Studio Code Remote-WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl&azure-portal=true).
    - [Visual Studio Code CodeLLDB extension](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)
    - [CMake Tools extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
    - [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

1. Open the .vscode/launch.json file in VS Code.
1. Update the [args] json property for the build configuration.
1. Add the following information.

    - DPS or IoT Central ID Scope.
    - Device ID.
    - Derived device key.
    - Network interface, eg wlan0, eth0.
    - CopyX HTTP Server URL.

    **"args": ["-s", "<YOUR_SCOPE_ID>", "-d", "<YOUR_DEVICE_ID>", "-k", "<YOUR_DERIVED_DEVICE_KEY>", "-n", "<YOUR_NETWORK_INTERFACE>", "-o", "<YOUR_OPEN_WEATHER_MAP_API_KEY>", "-u", "<COPYX_URL>" ],**

1. Save the launch.json file.
1. Select the **GCC** or **Clang** Kit.
1. Press <kbd>F5</kbd> to compile and launch the Altair emulator.

## Build the Altair 8800 emulator from the command line

Test that you can build the Altair 8800 project.

1. From a terminal window, go to the *Altair8800* folder that you cloned to your computer.
1. Run the following commands to compile the Altair project:

    ```bash
    cd AltairHL_emulator && \
    mkdir -p build && \
    cmake -B build && \
    cmake --build build --config release --target all -j 4 && \
    cd ..
    ```

1. Check the build completion message to confirm a successful build. The build completion message will be similar to `[100%] Built target serializer`. If the build process fails, check that you installed all the required packages.

### Run the Altair emulator from the command line

1. From a terminal window, go to the *Altair8800/AltairHL_emulator* folder that you cloned to your computer.
1. Before you start the emulator, you need the following information.

    1. ID_SCOPE: Azure IoT Central ID Scope
    1. DEVICE_ID: Azure IoT Central Device ID
    1. DERIVED_KEY: Azure IoT Central Device Derived Key
    1. OPEN_WEATHER_MAP_API_KEY: Open Weather Map API Key
    1. NETWORK_INTERFACE: Network interface name. eg wlan0, eth0
    1. COPYX_URL: CopyX HTTP Server URL

1. To start the emulator, run the following command.

    ```bash
    ./build/Altair_emulator -s ID_SCOPE -d DEVICE_ID -k DERIVED_KEY -o OPEN_WEATHER_MAP_API_KEY -n NETWORK_INTERFACE -u COPYX_URL
    ```

    To start the emulator and configure *copyx* to use the Retro Games repo, run the following command.

    ```bash
    ./build/Altair_emulator -s ID_SCOPE -d DEVICE_ID -k DERIVED_KEY -o OPEN_WEATHER_MAP_API_KEY -n NETWORK_INTERFACE -u https://raw.githubusercontent.com/AzureSphereCloudEnabledAltair8800/RetroGames/main
    ```

    To run the emulator as a background task.

    ```bash
    nohup ./build/Altair_emulator -s ID_SCOPE -d DEVICE_ID -k DERIVED_KEY -o OPEN_WEATHER_MAP_API_KEY -n NETWORK_INTERFACE -u https://raw.githubusercontent.com/AzureSphereCloudEnabledAltair8800/RetroGames/main &
    ```

### Build the Altair 8800 docker image

You can use a prebuilt Altair 8800 docker image. Run the following command to pull the prebuilt Docker image.

#### For AMD64 or ARM64 platforms

```bash
docker pull glovebox/altair8800
```

#### For Raspberry Pi ARM64 with Pi Sense HAT

```bash
docker pull glovebox/altair8800-pisense
```

### Build Docker image from source

From a Terminal window, run the following commands.

1. Clone the repo

    ```bash
    git clone https://github.com/gloveboxes/Altair8800.Emulator.UN-X.git Altair8800
    ```

1. Go to the Altair repo folder on your computer.

    ```bash
    cd Altair8800/Docker
    ```

1. Raspberry Pi Sense HAT user. Enable the Pi Sense HAT.

   ```bash
   sed -i 's/#<REMOVE_THIS_COMMENT_TO_ENABLE_PI_SENSE_HAT>//g' dockerfile
   ```

1. If running the emulator as a shared service, then enable cloud service.

   ```bash
   sed -i 's/#<REMOVE_THIS_COMMENT_TO_ENABLE_CLOUD>//g' dockerfile
   ```

## Build docker images

First clear the Docker Buildx cache

```bash
docker buildx prune -a
```

### Altair on ARM64 and AMD64

```bash
docker buildx build . --platform linux/arm64,linux/amd64 --tag YOUR_DOCKER_ID/altair8800:latest --push
```

### Altair on ARM64 with Pi Sense HAT

```bash
docker buildx build . --platform linux/arm64 --tag YOUR_DOCKER_ID/altair8800-pisense:latest --push
```

### Altair as a shared service

```bash
docker buildx build . --platform linux/arm64,linux/amd64 --tag YOUR_DOCKER_ID/altair8800-cloud:latest --push
```

## Trouble shooting Raspberry Pi issues

1. Ensure strong WiFi connection
1. Disabling the WiFi power management can improve stability

    ```bash
    sudo iw wlan0 set power_save off
    ```
