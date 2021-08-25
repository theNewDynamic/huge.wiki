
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
- path: css/animations.css
```

### Hugo template
```html
<head>
{{ partial "huge/styles/tags "main" }}
{{ if .HasShortcode "carousel" }}
  {{ partial "huge/styles/tags (slice "css/animations.css" "carousel") }}
{{ end }}
</head>
```

### HTML
```html
<head>
  <link href="/css/main.min.521186f97ac646ae9d0c58157f76dc239e45141ce5b81c70e3e72781670fb9ff.css" rel="stylesheet">
  <link href="/css/transition.min.a20e5c64bbe576f4d4350a78e7616b0632d84cbfa501d8643bebc19a503bad83.css" rel="stylesheet">
  <style>.carousel{position:relative}.carousel.pointer-event{touch-action:pan-y}.carousel-inner{position:relative;width:100%;overflow:hidden}.etc{content:"etc"}</style>
</head>
```

## Config
Users need to declare their styles in the `styles` key of `_huge/config/styles.{yaml|json|toml}`

Each style declaration takes a number of parameters, only one being mandatory: the `path`. Here is the list of available keys:

- **path**\*: The path relative to the assets directory of the given file.
- name: A user defined string which serves as an alias when calling the style tags from the templates.
- inline (or internal?): A boolean, if set to true the style will be considered 'internal' and printed inside a `<style>` tag rather than requested through a `<link>` tag.

And add them to head like this: 

```yaml
{{ styles "main" "carousel" }}
```

The files are published (if not inline) at `/styles/{name}.{hash?}css`

## Defaults
Any given styles has some set of defaults. they are the following
```yaml
name: (defaults to path)
integrity: false
minify: production
fingerprint: production
inline: false
```
## Security / Fingerprinting

For security and fingerprinting. The default is to minify and fingerprint in production. But to control this behaviour, on any given style, user can set `minify` and `fingerprint` to `production` (default) or `always` or `never`.
One day we could check any string which is not `always` or `never` against the site environment.

For integrity, the user can set `integrity` to true, and it will be used whenever `fingerprint` is applied.