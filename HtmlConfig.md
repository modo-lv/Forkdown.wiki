# HtmlConfig
Loaded from `forkdown.html.config.yaml` file in the project root.

#### `defaultColumnWidth`
* Default value: `350px`
* LESS: `@fd--default-column-width`
* JavaScript: `Forkdown.layout.defaultColumnWidth` (after `.init()`)

Default minimum width that a column is allowed to be in a multi-column layout. "Small" column layouts use half this width.

Must be a value that isn't relative to parent element size. `em`, `rem`, `px` and similar should work fine, maybe even `vh` (untested). Percentages won't work, and, even if they did, they would just create non-collapsible columns causing horizontal scrolling on smaller screens.