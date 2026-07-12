# Howto: Send HomeKit Notifications To LaMetric TIME

> Alpha release: this plugin is `0.1.0-alpha.0`. Use it for testing and early feedback. Validate behavior with your own LaMetric TIME before relying on it for important alerts.

## Prerequisites

- Homebridge `^1.6.0 || ^2.0.0`.
- Node.js `^22.12.0 || ^24.0.0`.
- A LaMetric TIME reachable from the Homebridge host on the local network.
- The LaMetric local Device API key.

## 1. Install The Plugin

```sh
npm install -g homebridge-lametric-time
```

For local development from the repository:

```sh
npm install
npm run build
npm link
```

## 2. Add A LaMetric Device

In Homebridge UI, add the `LaMetricTime` platform and configure at least one device:

```json
{
  "id": "salon",
  "name": "LaMetric Salon",
  "host": "192.168.1.50",
  "protocol": "http",
  "port": 8080,
  "apiKey": "YOUR_LOCAL_API_KEY",
  "timeoutMs": 5000,
  "retryCount": 2,
  "retryBackoffMs": 500
}
```

Use only a host name or IP address in `host`, not a full URL. HTTP usually uses port `8080`; HTTPS usually uses port `4343`.

## 3. Create A Message

Example message exposed as a HomeKit switch:

```json
{
  "id": "front-door-open",
  "name": "Porte ouverte",
  "deviceIds": ["salon"],
  "exposeSwitch": true,
  "autoResetMs": 1000,
  "cooldownMs": 5000,
  "priority": "info",
  "iconType": "none",
  "cycles": 1,
  "frames": [
    {
      "order": 0,
      "icon": "a1234",
      "text": "Porte {{name}} ouverte"
    }
  ],
  "sound": {
    "enabled": true,
    "category": "notifications",
    "id": "positive1",
    "repeat": 1
  }
}
```

The plugin supports `{{date}}`, `{{time}}`, `{{name}}`, and `{{value}}`. Templates do not execute JavaScript.

## 4. Create An Apple Home Automation

1. Open Apple Home.
2. Create an automation triggered by a sensor, for example a contact sensor opening.
3. Select the virtual switch created by Homebridge, for example `Porte ouverte`.
4. Set the switch to On.
5. When the automation runs, the plugin sends the LaMetric notification and resets the switch to Off after `autoResetMs`.

## 5. Troubleshooting

- `401`: check the LaMetric local API key. The plugin authenticates as `dev:<apiKey>`.
- Timeout: verify the Homebridge host can reach the LaMetric IP/host and port.
- `404`: verify the Device API v2 endpoint and configured protocol/port.
- `429`: increase `globalDelayMs`, add message cooldown, or reduce repeated automations.

## Security Notes

- The plugin sends notifications only to configured local LaMetric devices.
- It does not use cloud services or telemetry.
- API keys and Authorization headers are not logged.
- HTTPS local self-signed certificates may be rejected by Node; use HTTP on a trusted local network unless you provide a valid certificate path outside the plugin.
