# homebridge-lametric-time-messenger

## English

Welcome to the `homebridge-lametric-time-messenger` wiki.

This Homebridge plugin sends local notifications to one or more LaMetric TIME V2 / 2022+ clocks.

### Pages

- [Homebridge UI configuration options](Configuration-Options)

### Compatibility

- LaMetric TIME V2 / 2022+ only.
- First-generation LaMetric TIME devices are not supported.
- Homebridge `^1.6.0 || ^2.0.0`.
- Node.js `^22.12.0 || ^24.0.0`.

### How it works

The plugin creates virtual HomeKit switches. An Apple Home automation can turn on a switch, which sends a local notification to the configured LaMetric device or devices.

## Français

Bienvenue dans le wiki de `homebridge-lametric-time-messenger`.

Ce plugin Homebridge permet d’envoyer des notifications locales vers une ou plusieurs LaMetric TIME V2 / 2022+.

### Pages

- [Options de configuration Homebridge UI](Configuration-Options)

### Compatibilité

- LaMetric TIME V2 / 2022+ uniquement.
- LaMetric TIME première génération non prise en charge.
- Homebridge `^1.6.0 || ^2.0.0`.
- Node.js `^22.12.0 || ^24.0.0`.

### Principe

Le plugin crée des switches HomeKit virtuels. Une automatisation Apple Maison peut activer un switch, ce qui envoie une notification locale à la ou aux LaMetric configurées.
