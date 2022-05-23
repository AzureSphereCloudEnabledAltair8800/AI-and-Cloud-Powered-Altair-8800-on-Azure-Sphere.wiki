# Deploy the Altair emulator to Azure Sphere

## Clone the repo

1. Clone the repo

    ```bash
    git clone https://github.com/AzureSphereCloudEnabledAltair8800/AzureSphereAltair8800_V2.git Altair8800Emulator
    ```

1. Initialize and update the repo submodules

    ```bash
    cd Altair8800Emulator && git submodule update --init --recursive
   ```

## Supported configurations

### Storage options

There are two storage options

1. Azure Sphere real-time difference disk service. The differencing disk enables approximately 100 KB of read/write storage for the Altair.

    - No addition hardware is required.
    - Disk changes are lost if the device is reset or power is cycled.

1. [MikreoE SD Card Click](https://www.mikroe.com/microsd-click). The SD Card must be formatted.

### Display options

1. No display is the default.
1. [MikroE 8800 Retro Click](https://www.mikroe.com/8800-retro-click)
1. Build you own [Altair Front Panel Kit](https://github.com/AzureSphereCloudEnabledAltair8800/AzureSphereAltair8800.Hardware)

## Support configuration combinations

The following table shows the compatible hardware combinations.

| Device  | Differencing Disk Service  |  SD Card Click
|---|:--:|:---:|
|  No display |  X  | X |
|  8800 Retro Click (Avnet only) | X | X |
| Altair Front Panel (Avnet and Seeed Studio) | X | |

## Deploying the Storage Options

### Deploying the differencing disk service

1. Open a Terminal windows and navigate to the **AltairRT_imagepackages** folder.
1. Run the following command to deploy the differencing disk.

    ```bash
    azsphere device sideload deploy -p AltairRT_difference_disk_service.imagepackage
    ```

### Deploying SD Card support

#### Deploy the SD Card service

Ensure the MikroE SD Card click is plugged in Click Socket 1 on the Avnet Azure Sphere board.

1. Open a Terminal windows and navigate to the **AltairRT_imagepackages** folder.
1. Run the following command to deploy the SD Card service.

    Avnet Azure Sphere Rev 1.

    ```bash
    azsphere device sideload deploy -p AltairRT_sd_card_service_avnet_rev_1.imagepackage
    ```

    Avnet Azure Sphere Rev 2.

    ```bash
    azsphere device sideload deploy -p AltairRT_sd_card_service_avnet_rev_2.imagepackage
    ```

#### Format the SD Card

1. Open a Terminal windows and navigate to the **AltairRT_imagepackages** folder.
1. Run the following command to deploy the SD Card format drive A: service.

    ```bash
    azsphere device sideload deploy -p AltairHL_sd_card_format_a.imagepackage
    ```

1. When the application deployment has completed, press button A on the Avnet Azure Sphere board to format the A: Drive. The green LED will light up while formatting in progress.

1. Run the following command to deploy the SD Card format drive B: service.

    ```bash
    azsphere device sideload deploy -p AltairHL_sd_card_format_b.imagepackage
    ```

1. When the application deployment has completed, press button A on the Avnet Azure Sphere board to format the B: Drive. The green LED will light up while formatting in progress.

## CMakeList configuration

Open the **AltairHL_emulator** folder is Visual Studio Code.

1. Update the CMakeList.txt configuration file

    The CMakeList.txt file must be configured to match your hardware. The following snippet of CMakeList shows the available configuration options.

    ```cmake
    # SELECT DEVELOPER BOARD ##########################################################################################
    #
    set(AVNET TRUE "AVNET Azure Sphere Starter Kit Revision 1 ")
    # set(AVNET_REV_2 TRUE "AVNET Azure Sphere Starter Kit Revision 2 ")
    # set(SEEED_STUDIO_RDB TRUE "Seeed Studio Azure Sphere MT3620 Development Kit (aka Reference Design Board or rdb)")
    # set(SEEED_STUDIO_RDB_ETHERNET TRUE "Seeed Studio Azure Sphere MT3620 Development Kit with ethernet shield")
    # set(SEEED_STUDIO_MDB TRUE "Seeed Studio Azure Sphere Mini Developer Board")
    #
    ###################################################################################################################

    # SELECT FRONT PANEL CONFIG #######################################################################################
    #
    set(ALTAIR_FRONT_PANEL_NONE TRUE "Altair on Azure Sphere with no panel.")
    # set(ALTAIR_FRONT_PANEL_RETRO_CLICK TRUE "Avnet with the MikroE 8800 Retro Click")
    # set(ALTAIR_FRONT_PANEL_KIT TRUE "Altair front panel board")
    #
    ###################################################################################################################

    # ENABLE SD CARD ##################################################################################################
    #
    # The MikroE microSD Click works with the Avnet Azure Sphere Starter Kit Rev 1 and Rev 2 when in Socket 1.
    # The MikroE microSD Click works with the Mikroe 8800 Retro Click in Socket 2
    # Uncomment the "set(MICRO_SD_CLICK" line below to enable the MikroE microSD Click
    #
    # set(MICRO_SD_CLICK TRUE "MikroE microSD Click for CP/M read/write to SD Card")
    #
    ###################################################################################################################
    ```

1. Deploy the Altair emulator to the Azure Sphere.

    1. Ensure **Release** configuration is selected.
    1. Press <kbd>ctrl+F5</kbd> to compile and deploy the Altair emulation application to your Azure Sphere.

1. Connect the Web Terminal to the Altair emulator

    1. Get the IP Address of your Azure Sphere. From the command line, running the following command.

    ```bash
    azsphere device show show-status
    ```

    1. From you web browser, navigate to [http://aterminal.z8.web.core.windows.net/](http://aterminal.z8.web.core.windows.net/).
    1. Enter your Azure Sphere IP Address.
    1. Click **Connect**.

        ![The image shows the web terminal connected to the Altair emulator](media/web_terminal_connected.png)

## Get started with the Altair emulator

To learn more about using the Altair emulator, refer to [Altair emulator web terminal](https://github.com/gloveboxes/Altair8800.Emulator.UN-X/wiki/01-introduction-to-the-Web-Terminal).
