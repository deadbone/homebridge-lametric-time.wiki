# homebridge-lametric-time-messenger

Bienvenue dans le wiki de `homebridge-lametric-time-messenger`.

Ce plugin Homebridge permet d’envoyer des notifications locales vers une ou plusieurs LaMetric TIME V2 / 2022+.

## Pages

- [Options de configuration Homebridge UI](Configuration-Options)

## Compatibilité

- LaMetric TIME V2 / 2022+ uniquement.
- LaMetric TIME première génération non prise en charge.
- Homebridge `^1.6.0 || ^2.0.0`.
- Node.js `^22.12.0 || ^24.0.0`.

## Principe

Le plugin crée des switches HomeKit virtuels. Une automatisation Apple Maison peut activer un switch, ce qui envoie une notification locale à la ou aux LaMetric configurées.
