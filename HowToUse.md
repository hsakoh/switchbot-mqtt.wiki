# How to use add-on

## TL;DR

1. Open Web UI
1. Select "Device Configuration" tab.
    1. Click `Fetch Devices By SwitchBotApi`.
    1. Check all the checkboxes for the devices (Enable, Polling, Webhook).
    1. Click `Save Changes`.
1. Select `Service Management` tab.
    1. Start `MqttCoreService`, then proceed to the next step.
    1. Start `PollingService`, then proceed to the next step.
    1. Start `WebhookService`
1. Done.


## Device configuration

### Basic

This add-on supports ingress, allowing you to open the configuration page by clicking "Open Web UI" from add-on's page.

If running on a separate Docker instance, you can access the interface on port 8099.

Once you've opened the configuration page, select "Device Configuration" from the top menu. This will take you to the device settings page.

* Clicking the `Fetch Devices By SwitchBotApi` button will list the physical devices and virtual infrared remote devices registered with SwitchBot. For more details, refer to the [API specifications](https://github.com/OpenWonderLabs/SwitchBotAPI#get-device-list).

* Clicking the `Save changes` to persist the configuration.

* When you click 'Restore changes', the configuration values will revert back to their original state before opening the page.

* Deleting a device on this screen will only make it invisible in the add-on. It will not be removed from the SwitchBot app and your account.
You can restore it by performing 'Fetch Devices By SwitchBotApi' again.
This functionality is intended to facilitate maintenance when commands or fields are added due to upgrades of the internal configuration file (CSV master).

![01_deivce_configuration](./images/01_deivce_configuration.png)

### Physical Devices

The first table is for configuring physical devices.

* Enabling the checkbox will make the corresponding device detectable by the MQTT integration.

* Enabling the Polling checkbox will result in notifying the device's status at specified intervals (in ISO8601 Duration format).
  * Since a button for manually retrieving the device status is sent to the MQTT integration, you can utilize it without automatic retrieval.
  * At the bottom of the table, you will find the expected number of API calls based on the current settings. Please consider this as a reference.
  * Currently, the limit is 10,000 API calls per day. You should aim for a value well below this threshold. Keep in mind that command operations also result in one API call per action, so set the frequency accordingly.
* Enabling the Webhook checkbox will lead to analyzing the content upon receiving a webhook, and subsequently notifying the device's status.

* Description field, you can overwrite the name of the device detected on Home Assistant from DeviceName.

#### Field and Command Detail

![02_device_detail](./images/02_device_detail.png)

* Pressing the plus button will enumerate the field items and command items for the device.
* Enabling the checkbox will make the corresponding field items and command items detectable by the MQTT integration.
* The Source Type indicates the values obtainable through polling and webhook.

#### Command test modal

* Commands have a Test Execution button available, allowing you to execute the API directly from this screen and test its functionality.
![03_command_test](./images/03_command_test.png)

### Virtual Infrared Remote Devices

There are no field items for virtual infrared remote devices.
You can configure default commands based on the RemoteDeviceType, as well as customizable commands.

* The default commands are displayed initially, but please note that they might not function as intended based on the custom settings in the SwitchBot app. It''s recommended to verify their functionality on this screen.
* For reference, refer to the [API specifications](https://github.com/OpenWonderLabs/SwitchBotAPI#send-device-control-commands) related to commands.

![04_customize](./images/04_customize.png)

* The example payload for preset commands is as follows:
  * `{"commandType":"command","command": "turnOn","parameter": "default"}`
  * `{"commandType":"command","command":"setPosition","parameter":"0,ff,70"}`

* The example payload for custom commands is as follows:
  * `{"commandType":"customize","command": "MyButtonName","parameter": "default"}`

* The example payload for tag commands is as follows:
  * `{"commandType":"tag","command": "1","parameter": "default"}`

#### Differences Between Customize and Tags

Tag commands are not documented in the API specifications.
Buttons that users have added arbitrarily in the SwitchBot app can be executed using `customize` by specifying their names.
Default operation buttons when a device is detected in the SwitchBot app or selected from the device list seem to be operable with this `tag` command type.
KeySet attempts to enumerate appropriate values as presets, but it may not cover all possibilities.
Try specifying various numerical values to achieve the desired behavior.

(Based on a limited range of testing, it seems that the buttons are assigned sequentially from the top left of the screen, with smaller numbers assigned first. Region-specific keys seem to have higher numbers assigned to them, such as specific keys for Japanese TVs.)

#### December 2024 Update
It seems that the undocumented tag command is no longer functioning.
You can achieve the same result by specifying a number (KeySet number) in the payload of the customize command.
Please refer to [this issue](https://github.com/hsakoh/switchbot-mqtt/issues/57#issuecomment-2564670179) as well.

## Starting the Services

This add-on operates three internal services..

![04_service_control](./images/04_service_control.png)

|Service|Description|
|--|--|
|MqttCoreService|The main functionality connects to the MQTT broker, reads device configurations, builds and sends Entity configuration information, and subscribes to command processing.|
|PollingService|This service retrieves device information at configured intervals for each device and sends the status to the MQTT broker.|
|WebhookService|Launch Ngrok and registers the Webhook URL with the SwitchBot service.|

Additionally, it runs as an ASP.NET Core Web application with a Webhook endpoint and hosts the BlazorServer of this configuration app itself.

After configuring the device, start the services.
The PollingService cannot be started until the MqttCore service is up and running.
The Webhook service requires activation when using Webhooks, even if Ngrok is not utilized, as registration through the SwitchBotAPI is necessary.

Once you have completed the device configuration and verified its functionality, it''s recommended to enable the AutoStartServices in add-on configuration.

## Screen image MQTT integration automatic discovery

![05_mqtt_devices](./images/05_mqtt_devices.png)

![06_ha_lovelace](./images/06_ha_lovelace.png)

As shown in the above screen, the current add-on implements commands with parameters in a way that they are detected as separate devices by the MQTT integration.

This was done because the intention was to represent parameters as a single command in the default created card.
