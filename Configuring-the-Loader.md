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

Custom [Traceur compilation options](https://github.com/google/traceur-compiler/wiki/Options-for-Compiling) can be set through `System.traceurOptions`, eg:

```javascript
System.traceurOptions = { annotations = true };
```

or if using Babel:

```javascript
System.babelOptions = { experimental: true };
```

### Finding the Transpiler

The transpiler is loaded as a module itself, so will follow normal paths rules.

To set custom paths to Babel or Traceur use paths configuration:

```javascript
System.paths['traceur'] = 'path/to/traceur.js';
```

Alternatively if you know that the transpiler will be needed, it will be detected from the global (`window[System.transpiler]`) when the first module is loaded, so can be loaded before ES6 Module Loader:

```html
<script src="traceur.js"></script>
<script src="es6-module-loader.js"></script>
```