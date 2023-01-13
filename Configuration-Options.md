| Property                          | Required | Default            |
|-----------------------------------|----------|--------------------|
| [version](#version)               | Required |                    |
| [themes](#themes)                 | Optional | `null`             |
| [plugins](#plugins)               | Optional | `null`             |
| [seedsPath](#seedspath)           | Optional | `cypress/seeds`    |
| [multisite](#multisite)           | Optional | `false`            |
| [url](#url)                       | Optional | `http://localhost` |
| [port](#port)                     | Optional | `80`               |
| [dbPort](#dbport)                 | Optional | `3306`             |
| [configFile](#configfile)         | Optional | `null`             |
| [config](#config)                 | Optional | `null`             |
| [timezone](#timezone)             | Optional | `null`             |
| [muPlugins](#muplugins)           | Optional | `null`             |
| [wpContent](#wpcontent)           | Optional | `null`             |
| [locale](#locale)                 | Optional | `en_US`            |
| [phpVersion](#phpversion)         | Optional | `7.4`              |
| [phpMemoryLimit](#phpMemoryLimit) | Optional | `128M`             |

## version

- Type: any of the following: `string` or `string[]`
- Example: `["5.4", "5.5"]`

## themes

- Type: `string[]`
- Example: `["./path/to/theme"]`

## plugins

- Type: `string[]`
- Example: `["./path/to/plugin", "./another/path/to/plugin"]`

## seedsPath

- Type: `string`
- Example: `cypress/seeds`

## multisite

- Type: any of the following: `boolean` or `string`
- Example: `true`

## url

- Type: any of the following: `boolean` or `string`
- Example: `my-wordpress-site.test`

## port

- Type: `number`
- Example: `3000`

## dbPort

- Type: `number`
- Example: `3307`

## configFile

- Type: `string`
- Example: `path/to/config.php`

### constraints

**pattern**: the string must match the following regular expression: 

```regexp
^.*.php$
```

[try pattern](https://regexr.com/?expression=%5E.*.php%24 "try regular expression with regexr.com")

## config

- Type: `object` 

## timezone

- Type: `string`

## muPlugins

`muPlugins`

- Type: `object` 

| Property      | Required |
|---------------|----------|
| [vip](#vip)   | Optional |
| [path](#path) | Optional |

### vip

- Type: `boolean`

### path

- Type: `string`

## wpContent

`wpContent`

- Type: `object` 

| Property                        | Required |
|---------------------------------|----------|
| [path](#path)                   | Required |
| [activeTheme](#activeTheme)     | Optional |
| [activePlugins](#activePlugins) | Optional |

## path

- Type: `string`
- Example: `path/to/wp-content`

## activeTheme

- Type: `string`

## activePlugins

- Type: `string[]`

## locale

Set the locale of WordPress. Any locale set is dependent on compatibility as outlined in the [WordPress polyglot and locales page.](https://make.wordpress.org/polyglots/teams/)

- Type: `string`

## phpVersion

Set the version of PHP to run the WP Cypress environment on.

- Type: `number`

## phpMemoryLimit

Set the memory limit of PHP running on the created environment.

- Type: `string`
- Example: `1G` — 1 Gigabyte
