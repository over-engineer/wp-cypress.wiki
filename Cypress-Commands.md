
| Command          | Description                                        | Params                    | Example                                                         |
|------------------|----------------------------------------------------|---------------------------|-----------------------------------------------------------------|
| wp               | Execute the WP CLI                                 | Command `[String]`        | `cy.wp('cli version')`                                          |
| seed             | Seed the database with the given seeder            | Seed name `[String]`      | `cy.seed('MySeeder')`                                           |
| cleanThenSeed    | Run the seeder clean method then seed the database | Seed name `[String]`      | `cy.cleanThenSeed('MySeeder')`                                  |
| seedClean        | Run the seeder clean method                        | Seed name `[String]`      | `cy.seedClean('MySeeder')`                                      |
| installTheme     | Install a theme                                    | Theme name `[String]`     | `cy.installTheme('my-theme')`                                   |
| activateTheme    | Activate a theme                                   | Theme name `[String]`     | `cy.activateTheme('my-theme')`                                  |
| installPlugin    | Install a plugin                                   | Plugin name `[String]`    | `cy.installPlugin('my-plugin')`                                 |
| activatePlugin   | Activate a plugin                                  | Plugin name `[String]`    | `cy.activatePlugin('my-plugin')`                                |
| deactivatePlugin | Deactivate a plugin                                | Plugin name `[String]`    | `cy.deactivatePlugin('my-plugin')`                              |
| visitAdmin       | Visit the WordPress admin panel                    | None                      | `cy.visitAdmin()`                                               |
| editPost         | Visit a post's edit page                           | Post ID `[Number]`        | `cy.editPost(1)`                                                |
| saveCurrentPost  | If on a post's edit page, save the post            | None                      | `cy.saveCurrentPost()`                                          |
| setSelection     | If a text input is active, set the selection       | Text to select `[String]` | `cy.get('.editable-element').click().setSelection('selection')` |
| switchUser       | Log in as a different user                         | User `[String]`           | `cy.switchUser('editor')`                                       |
| logout           | Log out from the current user                      | None                      | `cy.logout()`                                                   |
