Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-loom
```

Then give `loom` the ID at the end of the video's address, here `https://www.loom.com/share/763f34fbfd4d4b96bd9422dd1c041201`:

```go-html-template
{{< loom 763f34fbfd4d4b96bd9422dd1c041201 >}}
```

Its style goes into the bundle of [module-css-bundler](https://github.com/faetools/module-css-bundler), so each page needs `{{ partial "head/css" . }}` in its head.
