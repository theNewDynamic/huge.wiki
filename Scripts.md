
## TL;DR:

### HUGE Config!
```yaml
# _huge/config/scripts.yaml
scripts:

- name: main
  path: js/index.js

- name: carousel
  path: js/carousel/index.js
  params:
    title: Land of surprises!
    slides:
    - title: What an adventure
      url: /adventures
    - title: What a disapointment
      url: /disapointment
    #[...]
```

### Hugo template
```html
<head>
<!-- main -->
{{ partial "huge/styles/scripts "main" }}
{{ if .IsHome }}
  <!-- carousel -->
  {{ partial "huge/styles/scripts "carousel" }}
{{ end }}
</head>
```

### JavaScript
```js
import * as params from '@params';
// Yes we can inject values from the config with params!
const carousel = require('./carousel')
document.getElementById("#carousel").html = carousel.init(params.title, params.slides)
```

### HTML
```html
<head>
  <!-- main -->
  <script crossorigin="anonymous" defer="defer" src="/js/index.07a5a[...]99251.js" type="text/javascript"></script>
  <!-- carousel -->
  <script crossorigin="anonymous" defer="defer" src="/js/carousel/index.a6ecf[...]158e0.js" type="text/javascript"></script>
</head>
```

## Declaring the project's scripts!
Users need to declare their scripts in the `scripts` key of `_huge/config/scripts.{yaml|json|toml}`

Each script declaration takes a number of parameters, only one being mandatory: the `path`. Here is the list of available keys:

- **path**\*: The path relative to the assets directory of the given file.
- **name**: A user defined string which serves as an alias when calling the script tags from the templates.
- **internal**: A boolean, if set to true the script will be considered 'internal' and its content printed inside the `<script></script>` tag rather than requested as ecternal through the tags's `src` attribute. Defaults to `false`
- **fingerprint**: A string pointing to the environment (as defined in `huge/env/Get`) in which to perform the fingerprinting operation. Also available options are `always` or `never`. Defaults to `production`.
- **minify**: Same as the above for the minifying operation.
- **integrity**: A boolean. If set to `true` and `integrity` is enabled it will add the `integrity` attribute with hash to the printed tag. Defaults to `false`.
- **[Hugo settings], passed on as is**: (https://gohugo.io/hugo-pipes/js#options):
  - inject. A slice.
  - externals. A slice.
  - params. A map
  - shims. A map
  - target. A string

## Printing the script tags!

The "huge/scripts/tags" partial is used to print the tags of some of the declared scripts in the templates.

It takes as parameter either a lone string, or a slice of strings. The strings must match the `name` or the `path` of a declared script. For each referenced script, the partial will print the appropriate tag(s) depending on the settings discussed above.

```html
{{ partial "huge/scripts/tags" (slice "main" "carousel") }}
```