## File structure

There are two file directory structures of which to be aware. There is a *framework* directory structure and a *common application* directory structure.

### The framework directory structure:
This is the guts of the framework. If you are using Bower to pull Humble Kit into your application, you can typically find these files at `vendor/assets/bower_components/humblekit/`

```
stylesheets
├── base/
| |
| ├── _mixins.scss
| ├── _reset.scss
| ├── _typography.scss
| └── _variables.scss
├── elements/
| |
| ├── _flex.scss
| ├── _forms.scss
| ├── _links.scss
| ├── _lists.scss
| └── _tables.scss
├── modules/
| |
| ├── _buttons.scss
| └── _media.scss
├── structure/
| |
| ├── _containers.scss
| ├── _grid.scss
| └── _layout.scss
├── theme/
|
├── _decorations.scss
└── _skins.scss
```

### The common application directory structure:
This is a suggested file organization when developing a new internal application. App-specific stylesheets should go under `site/`, organized in whatever way best suits the application (e.g. `site/modules/` is a good way to organize reusable UI elements)

```
stylesheets
├── site/
| |
| ├── _colors.scss (declare app-specific color variables here)
| ├── external/
| |   └──_external.scss (manifest for external directory files)
| └── (other app-specific stylesheets go here, too)
├── _custom_variables.scss (override default variables framework options here)
├── _humblekit_extensions.scss (declare framework overrides or extensions here)
├── _stitch-fix-bootstrap.scss (bootstrap component manifest and overrides go here)
└── application.scss
```
