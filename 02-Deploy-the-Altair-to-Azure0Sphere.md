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

**NOTE THE FORMATTING PROCESS HAS CHANGED AND THE DOCS WILL UP UPDATED BY JULY 14 2022**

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

Open the **AltairHL_emulator** folder with Visual Studio Code.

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

## Azure Sphere security configuration

The Altair connects to a number of services and these need to be declared in the **app_manifest.json** file otherwise the Altair emulator will not be able to connect to services.

### IoT Central

For information on connecting Azure Sphere to IoT Central, refer to [Set up Azure IoT Central to work with Azure Sphere](https://docs.microsoft.com/azure-sphere/app-development/setup-iot-central?tabs=cliv2beta).

To connect the Altair to IoT Central you need to declare:

- The IoT ID Scope
- The IoT Central URLs
- Your Azure Sphere Tenant ID



### Open Weather Map weather and pollution service

To connect the Altair to Open Weather Map weather and pollution services you need to declare the Open Weather Map API key. For more information about create Open Weather Map API keys, refer to [Connect Open Weather Map](https://github.com/gloveboxes/Altair8800.Emulator.UN-X/wiki/07-Create-weather-service-keys)

### CopyX Configuration

CopyX enables you to copy files from a HTTP server to the Altair emulator filesystem. You can copy files from the retro games repo or serve files from VS Code.

#### Retro games repo

To connect the Altair emulator to retro games repo you need to declare:

- The CopyX URL command argument
- The COPYX URL allowed connection

The URL for the retro games repo is [https://raw.githubusercontent.com/AzureSphereCloudEnabledAltair8800/RetroGames/main](https://raw.githubusercontent.com/AzureSphereCloudEnabledAltair8800/RetroGames/main).

#### Edit and serve files from VS Code

To learn how you can use CopyX to edit files with Visual Studio, refer to [Edit Files](https://github.com/gloveboxes/Altair8800.Emulator.UN-X/wiki/12-Editing-files).

### Default app_manifest.json

The following is default project app_manifest.json file. Open the Altair emulator app_manifest.json file and update.

```json
{
  "SchemaVersion": 1,
  "Name": "AltairHL_emulator",
  "ComponentId": "ac8d863a-4424-11eb-b378-0242ac130002",
  "EntryPoint": "/bin/app",
  "CmdArgs": [
    "--ScopeID",
    "REPLACE_WITH_YOUR_WITH_YOUR_ID_SCOPE",
    "-o",
    "REPLACE_WITH_YOUR_OPEN_WEATHER_MAP_API_KEY",
    "-u",
    "REPLACE_WITH_YOUR_COPYX_URL"
  ],
  "Capabilities": {
    //  Uncomment the following line to enable SPI on ISU1 for the Altair Front Panel
    // "SpiMaster": [ "$MT3620_ISU1_SPI" ],
    "MutableStorage": {
      "SizeKB": 64
    },
    "Gpio": [
      "$AZURE_CONNECTED_LED",
      "$SWITCHES_LOAD",
      "$SWITCHES_CHIP_SELECT",
      "$LED_MASTER_RESET",
      "$LED_STORE",
      "$LED_OUTPUT_ENABLE",
      "$BUTTON_A",
      "$BUTTON_B",
      "$LED_RED",
      "$LED_GREEN",
      "$LED_BLUE"
    ],
    "PowerControls": [
      "SetPowerProfile"
    ],
    "AllowedTcpServerPorts": [
      8082
    ],
    "I2cMaster": [
      "$ISU2"
    ],
    "AllowedConnections": [
      "global.azure-devices-provisioning.net",
      "api.openweathermap.org",
      "get.geojs.io",
      "REPLACE_WITH_YOUR_IOT_CENTRAL_URLS",
      "REPLACE_WITH_YOUR_COPYX_URL"
    ],
    "DeviceAuthentication": "REPLACE_WITH_YOUR_AZURE_SPHERE_TENANT_ID",
    "AllowedApplicationConnections": [
      "2e319eae-7be5-4a0c-ba47-9353aa6ca96a",
      "9b684af8-21b9-42aa-91e4-621d5428e497",
      "005180bc-402f-4cb3-a662-72937dbcde47",
      "6583cf17-d321-4d72-8283-0b7c5b56442b"
    ]
  },
  "ApplicationType": "Default"
}
```

### Enable Front Panel kit

If you have built an Altair Front Panel, you need to enable Azure Sphere SPI on ISU1.  Open the **app_manifest.json** file and uncomment the following line.

```text
//  Uncomment the following line to enable SPI on ISU1 for the Altair Front Panel
// "SpiMaster": [ "$MT3620_ISU1_SPI" ],
```

## Deploy the Altair emulator to the Azure Sphere.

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
