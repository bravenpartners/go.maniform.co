# go.maniform.co

The import path host for Maniform's Go modules. Each page carries the `go-import` and `go-source` tags that point an import path at its repository. `404.html` carries the same tags, so every subpath resolves too.

To add a product, add its two tags to `index.html`, `404.html` and a `<product>.html` of its own.
