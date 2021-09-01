HUGE/Styles handles the project's styles.

## TL;DR:

### HUGE CONFIG!
```yaml
# _huge/config/styles.toml
styles:

- name: main
  path: css/main.scss
  use:
   - tailwind

- name: carousel
  path: css/carousel.css
  inline: true
  fingerprint: never
  minify: production

- path: css/libs/animations.css
  integrity: true
```

### Hugo template
```html
<head>
<!-- main -->
{{ partial "huge/styles/tags "main" }}
{{ if .IsHome }}
  <!-- animations, carousel -->
  {{ partial "huge/styles/tags (slice "css/animations.css" "carousel") }}
{{ end }}
</head>
```

### HTML
```html
<head>
  <!-- main -->
  <link href="/css/main.min.52118[...]0fb9ff.css" rel="stylesheet">

  <!-- animations, carousel -->
  <link href="/css/libs/animations.min.a20e5[...]bad83.css" integrity="sha256-UhGG+XrGRq6dDFgVf3bcI55FFBzluBxw4+cngWcPuf8=" rel="stylesheet">
  <style>.carousel{position:relative}.carousel.pointer-event{touch-action:pan-y}.carousel-inner{position:relative;width:100%;overflow:hidden}.etc{content:"etc"}</style>
</head>
```

## Declaring the project's styles
Users need to declare their styles in the `styles` key of `_huge/config/styles.{yaml|json|toml}`

Each style declaration takes a number of parameters, only one being mandatory: the `path`. Here is the list of available keys:

- **path**\*: The path relative to the assets directory of the given file.
- **name**: A user defined string which serves as an alias when calling the style tags from the templates.
- **internal**: A boolean, if set to true the style will be considered 'internal' and printed inside a `<style>` tag rather than requested through a `<link>` tag. Defaults to `false`
- **fingerprint**: A string pointing to either the environment (as defined in [`huge/env/Get`](Env#hugeenvget)) or `always` or `never`. Defaults to `production`. [See huge/env/When](Env#hugeenvwhen)
- **minify**: Same as the above for the minifying operation.
- **integrity**: A boolean. If set to `true` and `fingerprint` is enabled it will add the `integrity` attribute with hash to the printed tag. Defaults to `false`.
- **use**: A list of transformations to perform on the style. Available transformations are: 
  - _postcss_: Run PostCSS on the style
  - _postprocess_: Delay the processing to the end of the build. For now it's mainly used for effectively purging CSS based on classes generated during the build.
  - _tailwind_: This transformation is a bit special as it will load its own. It adds to the file content the necessary [Tailwind declarations](https://tailwindcss.com/docs/installation#include-tailwind-in-your-css), run PostCSS and run PostProcess.
(Mention guide on using Tailwind with HUGE)

What about `tocss`, which turns a sass/scss file into css? As it only transform scss/sass files, HUGE applies this transformation on every files.

## Functions

### `huge/styles/tags`

The "huge/styles/tags" partial is used to print the tags of some of the declared styles in the templates.

#### Parameters

__A string__ matching the `name` or the `path` of a declared style.

__A slice of strings__ matching the `name` or the `path` of declared styles. Order will be respected.