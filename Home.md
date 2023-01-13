> **WP Cypress is in active development, the API may be unstable until `v1.0`. Where possible, we will try to maintain backwards compatibility. This documentation is relevant for versions > 0.8.0.**

## Requirements

WP Cypress is an NPM package that is designed to be installed on a per-project basis. Please ensure your machine has the following requirements installed.

- Node [version: `>=12.22.0`]
- NPM
- Docker

## Installation

> **This guide is for Cypress 10 or later. If you are on an older version of Cypress, please see the [legacy cypress](https://github.com/bigbite/wp-cypress/wiki/Legacy-Cypress#installation) guide.**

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

4. Add the support file to `/cypress/support/e2e.js` 

    ```javascript
    import '@bigbite/wp-cypress/lib/cypress-support';
    ```

5. Add the plugin to `/cypress.config.js`, under the `e2e` key

    ```javascript
    const { defineConfig } = require('cypress');
    const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');
    
    module.exports = defineConfig({
      e2e: {
        setupNodeEvents(on, config) {
          return wpCypressPlugin(on, config);
        },
      },
    });
    ```

6. Update `/cypress.config.js` with [your configuration](#configuration)

7. Start WP Cypress

    ```sh
    wp-cypress start
    ```

## Configuration

> **This guide is for Cypress 10 or later. If you are on an older version of Cypress, please see the [legacy cypress](https://github.com/bigbite/wp-cypress/wiki/Legacy-Cypress#configuration) guide.**

Configuration options are added to the [cypress configuration](https://docs.cypress.io/guides/references/configuration.html#Options) in `cypress.config.js` under the `wp` key. See the [configuration schema](https://github.com/bigbite/wp-cypress/wiki/Configuration-Options) for a full reference of available configuration.

### Example Configurations

##### Plugins/Theme

```javascript
const { defineConfig } = require('cypress');
const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      return wpCypressPlugin(on, config);
    },
  },
  wp: {
    version: ['5.5'],
    plugins: ['./path/to/plugin', './another/path/to/plugin'],
    themes: ['./path/to/theme'],
  },
});
```

##### Plugins/Theme with VIP

```javascript
const { defineConfig } = require('cypress');
const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      return wpCypressPlugin(on, config);
    },
  },
  wp: {
    version: ['5.5'],
    plugins: ['./path/to/plugin', './another/path/to/plugin'],
    themes: ['./path/to/theme'],
    muPlugins: {
      vip: true,
    },
  },
});
```

##### Plugins/Theme/Mu-plugins

```javascript
const { defineConfig } = require('cypress');
const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      return wpCypressPlugin(on, config);
    },
  },
  wp: {
    version: ['5.5'],
    plugins: ['./path/to/plugin', './another/path/to/plugin'],
    themes: ['./path/to/theme'],
    muPlugins: {
      path: './path/to/mu-plugins',
    },
  },
});
```

##### Plugins/Theme/Mu-plugins with VIP

```javascript
const { defineConfig } = require('cypress');
const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      return wpCypressPlugin(on, config);
    },
  },
  wp: {
    version: ['5.5'],
    plugins: ['./path/to/plugin', './another/path/to/plugin'],
    themes: ['./path/to/theme'],
    muPlugins: {
      path: './path/to/client-mu-plugins',
      vip: true,
    },
  },
});
```

##### WP Content

```javascript
const { defineConfig } = require('cypress');
const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      return wpCypressPlugin(on, config);
    },
  },
  wp: {
    version: ['5.5'],
    wpContent: {
      path: './wp-content',
      activeTheme: 'twentytwentythree',
      activePlugins: ['my-plugin', 'akismet'],
    },
  },
});
```

##### WP Content with VIP

```javascript
const { defineConfig } = require('cypress');
const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');

module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      return wpCypressPlugin(on, config);
    },
  },
  wp: {
    version: ['5.5'],
    wpContent: {
      path: './wp-content',
      activeTheme: 'twentytwentythree',
      activePlugins: ['my-plugin', 'akismet'],
    },
    muPlugins: {
      vip: true,
    },
    configFile: './wp-content/vip-config/vip-config.php',
  },
});
```

## Getting Started

Once installed, WP Cypress is executable from `./node_modules/.bin`. These commands are now available to run in your project root directory:

| Name  | Description                                        | Example                       | Flags          |
|-------|----------------------------------------------------|-------------------------------|----------------|
| start | Start a test environment                           | `wp-cypress start`            | `--no-volumes` |
| stop  | Stop the current test environment                  | `wp-cypress stop`             |                |
| wp    | Execute the WordPress CLI in the running container | `wp-cypress wp "cli version"` |                |

By default, WP Cypress will run on port `80` and be available to access at `http://localhost` unless a custom port number is specified in the configuration options, or you are using a multisite with custom domains and subdomains. In this case you should specify the `baseUrl` for cypress.

Start a test environment by running `wp-cypress start` in your project root directory. This may take a while as it builds and starts a new docker container — however, subsequent builds will be quicker. 

**Note: If you make a change to the configuration, you will need to re-run `wp-cypress start` and restart cypress for the changes to take effect.** 

### Having Trouble?

Try running `wp-cypress --help` or please refer to [Troubleshooting](https://github.com/bigbite/wp-cypress/wiki/Troubleshooting) for common issues.

### What next?

- Start writing tests! If you're new to Cypress, the [Cypress documentation](https://docs.cypress.io/guides/overview/why-cypress.html#In-a-nutshell) is a great place to start learning about how to write tests in Cypress.

- Learn more about how to use wp-cypress:
  -  [Core Concepts](https://github.com/bigbite/wp-cypress/wiki/Core-Concepts)
  -  [Seeds and Fixtures](https://github.com/bigbite/wp-cypress/wiki/Seeds-and-Fixtures)
  -  [Cypress Commands](https://github.com/bigbite/wp-cypress/wiki/Cypress-Commands)
  -  [Authentification and Users](https://github.com/bigbite/wp-cypress/wiki/Seeds-and-Fixtures)
