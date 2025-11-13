# SwitchBot-MQTT Wiki - AI Agent Instructions

## Project Overview
This wiki documents a Home Assistant add-on that bridges SwitchBot devices with MQTT, enabling integration through Home Assistant's MQTT discovery protocol. The add-on is built as a .NET 8 Blazor Web App.

## Architecture Components

### Three Core Services
The add-on operates three independent internal services that must be started in sequence:

1. **MqttCoreService** (start first): Connects to MQTT broker, reads device configurations, builds/sends entity config, and subscribes to command processing
2. **PollingService** (start after MqttCore): Retrieves device status at configured intervals and publishes to MQTT
3. **WebhookService** (start last): Launches ngrok (if configured) and registers webhook URL with SwitchBot API

### Data Flow Patterns
- **Orange arrows**: User operations on Ingress page
- **Green arrows**: Device/scene detection messages and API calls
- **Light blue arrows**: Device/scene operation messages and API calls  
- **Purple arrows**: Polling/webhook data flow to MQTT integration

## MQTT Topic Structure

### Discovery Topics for Sensor Fields
```
homeassistant/{sensor|binary_sensor}/{fieldSourceType}_{field}_{deviceId}/config
```
- `fieldSourceType`: status|webhook|both (indicates data source)

### Discovery Topics for Commands & Inputs
```
homeassistant/{button|select|number|text|scene}/{paramName}_{commandIndex}_cmd_{deviceId}/config
```

### Command Execution
```
switchbot/{deviceId}/cmd
```
Payload structure:
```json
{
  "CommandType": "command|customize|tag",
  "Command": "setPosition",
  "ParamName": "mode",
  "ParamValue": "Silent Mode"
}
```

### Manual Polling
```
switchbot/{deviceId}/polling
```
Payload: `"update"`

### Status Notifications
```
switchbot/{deviceId}/status
```
Contains device state with `status_timestamp` (polling) or `webhook_timestamp` (webhook)

## Device Configuration Concepts

### Physical vs Virtual Devices
- **Physical devices**: Have field items (status), support polling and webhooks, commands with parameters
- **Virtual infrared remote devices**: No field items, only commands (default preset commands + customizable commands)

### Command Types for IR Devices
1. **command**: Standard API commands with preset parameters
2. **customize**: User-defined button names from SwitchBot app
3. **tag**: Undocumented numeric button identifiers (deprecated as of Dec 2024 - use customize with KeySet numbers instead)

### Configuration Workflow
1. Click `Fetch Devices By SwitchBotApi` to populate device list
2. Enable checkboxes per device: Enable, Polling, Webhook
3. Expand device detail (plus button) to enable specific fields/commands
4. Use `Test Execution` button to verify commands before deployment
5. Click `Save Changes` to persist configuration

## Webhook Reception Methods

### Via ngrok (Recommended)
- Add-on downloads/installs ngrok internally
- Establishes outbound connection to ngrok
- No port forwarding required
- Webhook URL auto-registered via SwitchBot API during WebhookService startup

### Direct Reception (Without ngrok)
- Exposes port 8098 (`http://<host>:8098/webhook`)
- Requires manual port forwarding/public IP configuration
- Configure `HostUrl` in settings (excluding `/webhook` path)

## Key Configuration Options

### MQTT Connection
- `AutoConfig: true` - Detects Mosquitto broker via Home Assistant Supervisor API
- Set `AutoConfig: false` for custom brokers (provide Host, Port, Id, Pw, Tls)

### API Limits & Polling
- SwitchBot API limit: 10,000 calls/day
- Device configuration page shows expected API call count
- Each command execution = 1 API call
- Configure polling intervals in ISO8601 Duration format

### Advanced Settings
- `DeviceStatePersistence`: Persists last state to reduce "unknown" sensor duration after restarts (writes to filesystem on each notification)
- `MessageRetain:Entity` (default: true): MQTT config message retention
- `MessageRetain:State` (default: false): MQTT state message retention
- `EnforceDeviceTypes`: Force device type recognition by deviceId for devices missing type in API response

## Deployment Patterns

### Home Assistant Add-on (Primary)
- Install via repository URL: `https://github.com/hsakoh/ha-addon`
- Configuration in add-on options (YAML format)
- Ingress support for Web UI access
- Enable `AutoStartServices: true` after verifying configuration

### Standalone Docker
- Images published on GitHub Container Registry and DockerHub (amd64, aarch64, armv7)
- Expose port 8099 (WebUI) and 8098 (webhooks if needed)
- Mount `/data` volume
- Place `options.json` configuration at `/data/options.json`

### Development Environment
- .NET 8 SDK required
- Open solution in Visual Studio
- Configure via `appsettings.Development.json` (see `appsettings.Development_Example.json`)
- Build scripts: `./_compile_self/dotnet_publish.ps1` for pre-compilation

## Documentation Maintenance Guidelines

### File Structure
- `Home.md`: Navigation hub to other pages
- `HowToInstall.md`: Installation, configuration reference, deployment methods
- `HowToUse.md`: Device configuration workflows, UI interactions, command testing
- `InternalArchitecture.md`: MQTT topic structure, message formats, data flow
- `images/`: Screenshots and architecture diagram

### When Documenting New Features
- Update architecture diagram if service/data flow changes
- Provide payload examples for new MQTT topics
- Include screenshots for UI changes
- Cross-reference API specifications: https://github.com/OpenWonderLabs/SwitchBotAPI
- Note API limitations and best practices (e.g., daily call limits)

### Common Pitfalls to Document
- Service startup order dependency (MqttCore → Polling → Webhook)
- IR device command types and their evolution (tag → customize with KeySet)
- Webhook URL registration differences between ngrok and direct methods
- Device type enforcement for new/unrecognized devices
