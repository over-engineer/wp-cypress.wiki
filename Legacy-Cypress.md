> **This guide is for legacy versions of Cypress (9 or earlier). If you are on Cypress 10 or later, please see the [main guide](https://github.com/bigbite/wp-cypress/wiki/Home).**

## Installation

1. Install cypress

    ```sh
    npm i --save-dev cypress
    ```

2. Initialize cypress

    ```sh
    cypress open
    ```

3. Install WP Cypress

    ```sh
    npm i --save-dev @bigbite/wp-cypress
    ```

4. Add the support file to `/cypress/support/index.js`

    ```javascript
    import '@bigbite/wp-cypress/lib/cypress-support';
    ```

5. Add the plugin to `/cypress/plugins/index.js`

    ```javascript
    const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');
    
    module.exports = async (on, config) => {
      return wpCypressPlugin(on, config);
    }
    ```

6. Update `/cypress.json` with [your configuration](#configuration)

7. Start WP Cypress

    ```sh
    wp-cypress start
    ```

## Configuration

Configuration options are added to the [cypress configuration](https://docs.cypress.io/guides/references/configuration.html#Options) in `cypress.json` under the `wp` key. See the [configuration schema](https://github.com/bigbite/wp-cypress/wiki/Configuration-Options) for a full reference of available configuration.

### Example Configurations

##### Plugins/Theme

```json
{
    "wp": {
        "version": ["5.5"],
        "plugins": ["./path/to/plugin", "./another/path/to/plugin"],
        "themes": ["./path/to/theme"]
    }
}
```

##### Plugins/Theme with VIP

```json
{
    "wp": {
        "version": ["5.5"],
        "plugins": ["./path/to/plugin", "./another/path/to/plugin"],
        "themes": ["./path/to/theme"],
        "muPlugins": {
            "vip": true
        }
    }
}
```

##### Plugins/Theme/Mu-plugins

```json
{
    "wp": {
        "version": ["5.5"],
        "plugins": ["./path/to/plugin", "./another/path/to/plugin"],
        "themes": ["./path/to/theme"],
        "muPlugins": {
            "path": "./path/to/mu-plugins"
        }
    }
}
```

##### Plugins/Theme/Mu-plugins with VIP

```json
{
    "wp": {
        "version": ["5.5"],
        "plugins": ["./path/to/plugin", "./another/path/to/plugin"],
        "themes": ["./path/to/theme"],
        "muPlugins": {
            "path": "./path/to/client-mu-plugins",
            "vip": true
        }
    }
}
```

##### WP Content

```json
{
    "wp": {
        "version": ["5.5"],
        "wpContent": {
            "path": "./wp-content",
            "activeTheme": "twentytwentythree",
            "activePlugins": ["my-plugin", "akismet"]
        }
    }
}
```

##### WP Content with VIP

```json
{
    "wp": {
        "version": ["5.5"],
        "wpContent": {
            "path": "./wp-content",
            "activeTheme": "twentytwentythree",
            "activePlugins": ["my-plugin", "akismet"]
        },
        "muPlugins": {
            "vip": true
        },
        "configFile": "./wp-content/vip-config/vip-config.php"
    }
}
```
