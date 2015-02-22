### baseURL

All modules are loaded relative to the `baseURL`, which by default is set to the current page path.

We can alter this with:

```javascript
  System.baseURL = '/js/lib/';
  System.import('module'); // now loads "/js/lib/module.js"
```

> Note that using `System.import` to load URLs is not currently supported, instead use paths for this as documented below.

### Paths Implementation

_Note: This is a specification under discussion and not confirmed. This implementation will likely change._

The System loader provides paths rules used by the standard `locate` function.

For example, we might want to load `jquery` from a CDN location. For this we can provide a paths rule:

```javascript
  System.paths['jquery'] = '//code.jquery.com/jquery-1.10.2.min.js';
  System.import('jquery').then(function($) {
    // ...
  });
```

Any reference to `jquery` in other modules will also use this same version.

It is also possible to define wildcard paths rules. The most specific rule will be used:

```javascript
  System.paths['lodash/*'] = '/js/lodash/*.js'
  System.import('lodash/map').then(function(map) {
    // ...
  });
```

### Custom Compilation Options

Custom [Traceur compilation options](https://github.com/google/traceur-compiler/blob/master/src/Options.js#L25) can be set through `System.traceurOptions`, eg:

```javascript
System.traceurOptions = { annotations = true };
```

or if using Babel:

```javascript
System.babelOptions = { experimental: true };
```

### Finding the Transpiler

By default, SystemJS will look for the transpiler at either `babel.js` or `traceur.js` in the same folder as SystemJS itself. It will then also look for their runtimes at `babel-helpers.js` or `traceur-runtime.js`.

To set custom paths for these, data-attributes can be set on the script loading SystemJS itself:

```html
<script src="system.js"
  data-traceur-src="traceur.js"
  data-traceur-runtime-src="traceur-runtime.js"
  data-babel-src="babel.js"
  data-babel-helpers-src="babel-helpers.js"
>
```

Alternatively if you know that the transpiler will be needed, it can be preferable simply to include it before SystemJS itself:

```html
<script src="traceur.js"></script>
<script src="es6-module-loader.js"></script>
<script src="system.js"></script>
```