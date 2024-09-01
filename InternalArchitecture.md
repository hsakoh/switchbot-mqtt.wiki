# Internal Architecture

## Diagram of the add-on

This diagram illustrates the architecture of the add-on
![Add-On Diagram](./images/Architecture.png)

* Orange arrows: Represent operations on the Ingress page.
* Green arrows: Represent messages or API calls related to device and scene detection.
* Light blue arrows: Represent messages or API calls related to device and scene operation.
* Purple arrows: Represent the flow of information received via polling or Webhook to the MQTT integration.

## MQTT Details

### MQTT discovery Topic(for SensorField)

* Topic:`homeassistant/{type}/{fieldSourceType}_{field}_{deviceId}/config`
  * `{type}`=sensor|binary_sensor
  * `{fieldSourceType}`=status|webhook|both
* Payload Example: `homeassistant/sensor/both_battery_FFF921xxxxxx/config`

    ```yaml
    {
        "value_template": "{{ value_json['battery'] if (value_json['battery'] is defined and value_json['battery'] is not none) else states('sensor.both_battery_FFF921xxxxxx') }}",
        "state_topic": "switchbot/FFF921xxxxxx/status/both",
        "unit_of_measurement": "%",
        "state_class": "measurement",
        "name": "battery",
        "unique_id": "both_battery_FFF921xxxxxx",
        "object_id": "both_battery_FFF921xxxxxx",
        "device": {
            "identifiers": [
                "FFF921xxxxxx"
            ],
            "name": "Curtain",
            "manufacturer": "SwitchBot",
            "model": "Curtain"
        },
        "device_class": "battery"
    }
    ```

* Payload Example: `homeassistant/sensor/both_slidePosition_FFF921xxxxxx/config`

    ```yaml
    {
        "value_template": "{{ value_json['slidePosition'] if (value_json['slidePosition'] is defined and value_json['slidePosition'] is not none) else states('sensor.both_slidePosition_FFF921xxxxxx') }}",
        "state_topic": "switchbot/FFF921xxxxxx/status/both",
        "unit_of_measurement": "%",
        "state_class": "measurement",
        "name": "slidePosition",
        "unique_id": "both_slidePosition_FFF921xxxxxx",
        "object_id": "both_slidePosition_FFF921xxxxxx",
        "device": {
            "identifiers": [
                "FFF921xxxxxx"
            ],
            "name": "Curtain",
            "manufacturer": "SwitchBot",
            "model": "Curtain"
        },
        "icon": "mdi:curtains"
    }
    ```

### MQTT discovery Topic(for Command & Input)

* Topic:`homeassistant/{control}/{paramName}_{commandIndex}_cmd_{deviceId}/config`
  * `{control}`=button|select|number|text|scene

* Payload Example: `homeassistant/button/btn_1_cmd_FFF921xxxxxx/config`

    ```yaml
    {
        "payload_press": "action",
        "command_topic": "switchbot/FFF921xxxxxx/cmd",
        "command_template": "{\n  \"CommandType\": \"command\",\n  \"Command\": \"setPosition\",\n  \"ParamName\": \"btn\",\n  \"ParamValue\": \"{{value}}\"\n}",
        "name": "setPosition",
        "unique_id": "btn_1_cmd_FFF921xxxxxx",
        "object_id": "btn_1_cmd_FFF921xxxxxx",
        "device": {
            "identifiers": [
                "FFF921xxxxxxsetPosition"
            ],
            "name": "Curtain-setPosition",
            "manufacturer": "SwitchBot",
            "model": "Curtain"
        },
        "icon": "mdi:play-circle"
    }
    
    ```

* Payload Example: `homeassistant/select/mode_1_cmd_FFF921xxxxxx/config`

    ```yaml
    {
        "options": [
          "Performance Mode",
          "Silent Mode",
          "default mode"
        ],
        "command_topic": "switchbot/FFF921xxxxxx/cmd",
        "command_template": "{\n  \"CommandType\": \"command\",\n  \"Command\": \"setPosition\",\n  \"ParamName\": \"mode\",\n  \"ParamValue\": \"{{value}}\"\n}",
        "value_template": "{{\"default mode\"}}",
        "name": "mode",
        "unique_id": "mode_1_cmd_FFF921xxxxxx",
        "object_id": "mode_1_cmd_FFF921xxxxxx",
        "device": {
          "identifiers": [
            "FFF921xxxxxxsetPosition"
          ],
          "name": "Curtain-setPosition",
          "manufacturer": "SwitchBot",
          "model": "Curtain"
        }
      }
    ```

### Device Command Topic

* Topic:`switchbot/{deviceId}/cmd`
* Payload Example: `switchbot/FFF921xxxxxx/cmd`

    ```yaml
    {
        "CommandType": "command",
        "Command": "setPosition",
        "ParamName": "mode",
        "ParamValue": "Silent Mode"
    }
    ```

    ```yaml
    {
        "CommandType": "command",
        "Command": "setPosition",
        "ParamName": "index",
        "ParamValue": "1"
    }
    ```

    ```yaml
    {
        "CommandType": "command",
        "Command": "setPosition",
         "ParamValue": "100"
    }
    ```

    ```yaml
    {
       "ParamName": "position",
        "CommandType": "command",
        "Command": "setPosition",
        "ParamName": "btn",
        "ParamValue": "action"
    }
    ```

### Scene Command Topic

* Topic:`switchbot/scene/execute`
* Payload Example: `switchbot/scene/execute`

    ```text
    Scene GUID
    ```

### Manual Polling Topic

* Topic:`switchbot/{deviceId}/polling`
* Payload Example: `switchbot/FFF921xxxxxx/polling`

    ```text
    update
    ```

### Device Status Notification Topic

* Topic:`switchbot/{deviceId}/status`
* Payload Example: `switchbot/FFF921xxxxxx/status` Polling

    ```yaml
    {
        "deviceId": "FFF921xxxxxx",
        "deviceType": "Curtain",
        "hubDeviceId": "CA08BDxxxxx",
        "calibrate": true,
        "group": false,
        "moving": false,
        "slidePosition": 100,
        "version": "V6.5",
        "battery": 99,
        "status_timestamp": 1725069437447
    }
    ```

* Payload Example: `switchbot/FFF921xxxxxx/status` Webhook

    ```yaml
    {
        "deviceType": "Curtain",
        "deviceId": "FFF921xxxxxx",
        "calibrate": true,
        "group": false,
        "slidePosition": 93,
        "battery": 99,
        "timeOfSample": 1725067968102,
        "webhook_timestamp": 1725067969177
    }
    ```
