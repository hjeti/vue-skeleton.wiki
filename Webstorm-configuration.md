## ESLint
Enabling linting errors/warnings in Webstorm

1. In Webstorm go to File > Settings
2. In the settings menu go to Languages & Frameworks > JavaScript > Code Quality Tools > ESLint
3. Check Enable
4. Browse the ESLint package by clicking the '...' Button
5. Locate the current project root and go to node_modules > eslint
6. Enable 'Automatic Search'
7. Close the settings window by clicking 'Apply' and then 'OK'

## TSLint
Enabling linting errors/warnings in Webstorm

1. In Webstorm go to File > Settings
2. In the settings menu go to Languages & Frameworks > TypeScript > TSLint
3. Check Enable
4. Browse the TSLint package by clicking the '...' Button
5. Locate the current project root and go to node_modules > tslint
6. Enable 'Configuration file'
7. Browse to the configuration file by clicking the '...' Button
8. Navigate to the root of the project and select the `.tslintrc.js` file. **NOTE:** When you are on a mac and you don't see the file you have to press `Cmd + Shift + .` to toggle hidden files. Sometimes you have to navigate back to the parent folder before seeing hidden files.
9. Close the settings window by clicking 'Apply' and then 'OK'

## SCSSLint
Enabling SCSSLint in Webstorm.

1. Install [scss-lint](https://github.com/brigade/scss-lint#installation) (You might need to install ruby and [rubygem](https://rubygems.org/pages/download) first)
2. Download and install the [plugin](https://plugins.jetbrains.com/plugin/7530-scss-lint)
3. In Webstorm go to File > Settings
4. In the settings menu go to Other Settings > SCSS Lint
5. Check Enable
6. Browse to the SCSS Lint executable by clicking the '...' Button
7. Navigate to the bin folder of your ruby installation en select `scss-lint.bat`
8. Enable 'Let scss-lint search for config in current directory or user home'
11. Close the settings window by clicking 'Apply' and then 'OK'

## Code Style
JavaScript and TypeScript Linting is based on the Airbnb code style. Use the predefined code style to quickly format code that complies with the linting standards.

This code style is applied to:
- JavaScript
- TypeScript
- JSON

1. Download the file [Code Style - Vue Skeleton](https://github.com/hjeti/vue-skeleton/wiki/asset/configuration/Code_Style_-_Vue_Skeleton.xml)
2. In Webstorm go to File > Settings
3. In the settings window navigate to Editor > Code Style > JavaScript
4. Click the cog wheel icon (on older Webstorm versions 'Manage')
5. In the 'Code Style Schemes' window Click 'Import' and choose 'Intellij IDEA code style XML'
6. Browse to the downloaded code style file (Code_Style_-_Vue_Skeleton.xml)
7. Click 'OK' and close the 'Code Styles Schemes'
8. Close the settings window by clicking 'Apply' and then 'OK'

Existing code can now be easily formatted using 'CTRL + ALT + L' on windows or '⌥ + ⌘ + L' on Mac.

## Trailing spaces

ESlint/TSLint doesn't like trailing spaces and developers don't like to remove trailing spaces. Luckily Webstorm has a feature that can automatically remove trailing spaces on save. 

1. In Webstorm go to File > Settings
2. In the settings menu go to Editor > General
3. Select 'All' in the dropdown after 'Strip trailing spaces on Save':
4. Disable 'Always keep trailing spaces on caret line'
5. Close the settings window by clicking 'Apply' and then 'OK'

## Hot Reloading Issues

It can happen that webpack doesn't compiles or automatically updates/refreshes the website when a change to a file is made. This is caused by the 'safe write' setting of Webstorm so it's best to disable 'safe write'.

1. In Webstorm go to File > Settings
2. In the settings menu go to Appearance & Behavior > System Settings
3. Disable 'Use "safe write" (save changes to a temporary file first)'
4. Close the settings window by clicking 'Apply' and then 'OK'