# HtmlConfig
Loaded from `forkdown.html.config.yaml` file in the project root. Accessible in JavaScript through `Forkdown.htmlConfig`.

#### `minArticleWidth`
* Default value: `350px`
* LESS variable: `@fd--min-article-width`

Minimum width that any article element is allowed to be. Used in column layout calculations (does not affect non-column content).

Must be a value that isn't relative to parent element size. `em`, `rem`, `px` and similar should work fine, maybe even `vh` (untested). Percentages won't work, they create permanent columns causing horizontal scrolling on smaller screens.