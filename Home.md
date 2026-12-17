# homebridge-lametric-time-messenger Wiki

## English

Welcome to the `homebridge-lametric-time-messenger` wiki.

This Homebridge plugin sends local notifications to one or more LaMetric TIME V2 / 2022+ clocks.

### Pages

- [Homebridge UI configuration options](Configuration-Options)

### Compatibility

- LaMetric TIME V2 / 2022+ only.
- First-generation LaMetric TIME devices are not supported.
- Check `engines` in [`package.json`](https://github.com/deadbone/homebridge-lametric-time/blob/main/package.json) for supported Homebridge and Node.js releases. Use a Node.js release supported by your Homebridge installation.

### Scope

The plugin creates virtual HomeKit switches. An Apple Home automation can turn on a switch, which sends a local notification to the configured LaMetric device or devices. It talks only to configured local LaMetric hosts and does not use the LaMetric cloud.

### Scoped plugin readiness

The current npm package is `homebridge-lametric-time-messenger`.

If the Homebridge team later accepts the plugin into the scoped plugin program, the scoped package would be `@homebridge-plugins/homebridge-lametric-time-messenger`. The plugin keeps a stable HomeKit accessory UUID namespace so this future migration can preserve existing HomeKit accessories when the Homebridge scoped-plugin migration process is followed.

### Support

If this plugin is useful to you, you can support its maintenance through [GitHub Sponsors](https://github.com/sponsors/deadbone) or [Ko-fi](https://ko-fi.com/deadbone111019).

## Français

Bienvenue dans le wiki de `homebridge-lametric-time-messenger`.

Ce plugin Homebridge permet d’envoyer des notifications locales vers une ou plusieurs LaMetric TIME V2 / 2022+.

### Pages

- [Options de configuration Homebridge UI](Configuration-Options)

### Compatibilité

- LaMetric TIME V2 / 2022+ uniquement.
- LaMetric TIME première génération non prise en charge.
- Consultez `engines` dans [`package.json`](https://github.com/deadbone/homebridge-lametric-time/blob/main/package.json) pour connaître les versions de Homebridge et de Node.js prises en charge. Choisissez une version de Node.js compatible avec votre installation Homebridge.

### Perimetre

Le plugin crée des switches HomeKit virtuels. Une automatisation Apple Maison peut activer un switch, ce qui envoie une notification locale à la ou aux LaMetric configurées. Il communique uniquement avec les hôtes LaMetric locaux configurés et n'utilise pas le cloud LaMetric.

### Préparation aux plugins scopés

Le paquet npm actuel est `homebridge-lametric-time-messenger`.

Si l’équipe Homebridge accepte plus tard le plugin dans le programme des plugins scopés, le paquet scopé serait `@homebridge-plugins/homebridge-lametric-time-messenger`. Le plugin conserve un namespace UUID HomeKit stable afin que cette future migration puisse préserver les accessoires HomeKit existants lorsque la procédure de migration scoped de Homebridge est respectée.

### Soutenir

Si ce plugin vous est utile, vous pouvez soutenir sa maintenance via [GitHub Sponsors](https://github.com/sponsors/deadbone) ou [Ko-fi](https://ko-fi.com/deadbone111019).
