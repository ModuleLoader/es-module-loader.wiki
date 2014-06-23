### Extending the ES6 Loader

The ES6 specification defines a loader through five hooks:

* Normalize: Given the import name, provide the canonical module name.
* Locate: Given a canonical module name, provide the URL for the resource.
* Fetch: Given a URL for a resource, fetch its content.
* Translate: Given module source, make any source modifications.
* Instantiate: Given module source, determine its dependencies, and how to execute it.

Variations of these hooks can allow creating many different styles of loader.

Each hook can either return a result directly, or a promise for the result.

To use custom loader hooks, one would typically override the System loader hooks on the `System` global directly:

```javascript
  // store the old normalization function
  var systemNormalize = System.normalize;
  // override the normalization function
  System.normalize = function(name, parentName, parentAddress) {
    if (name == 'my/custom/rule')
      return 'custom/name';
    else
      return systemNormalize.call(this, name, parentName, parentAddress);
  }
```

### Creating a Custom Loader

A custom loader can be created with:

```javascript
  var myLoader = new LoaderPolyfill({
    normalize: ...,
    locate: ...,
    fetch: ...,
    translate: ...,
    instantiate: ...
  });
```

We can also clone the `System` loader in this way:

```javascript
  var systemClone = new Loader(System);
  systemClone.baseURL = '/';
  systemClone.paths = { '*': '*.js' };
```

### Extension Conventions

Cloning the loader can be very useful on the server when creating loader traces.

In order for this to work out, we have to follow some rules of binding when creating extensions.

These concepts are still being worked out, but the suggested form currently is:

```javascript
function myExtension(loader) {
  // 1. extension configuration is bound to the loader
  function getConfig(loader) {
     // 2. we can't assume that any default configuration already exists
    loader.myExtensionConfig = loader.myExtensionConfig || { ..defaults.. };
    return loader.myExtensionConfig;
  }

  // 3. private variables can never hold state that is unique to the loader instance
  var privateVar = 'stateless information';
  
  var oldNormalize = loader.normalize;
  loader.normalize = function(name, parentName, referrerName) {
    // 4. extension hooks ALWAYS rebind loader to reference the current loader
    var loader = this;

    return Promise.resolve(oldNormalize.call(this, name, parentName, referrerName)).then(function(name) {
      return doSomething(name, getConfig(loader));
    });
  }
}
```

### Loader Hooks

The signatures for all the loader hooks is provided below:

```javascript

/*
 * name: the unnormalized module name
 * parentName: the canonical module name for the requesting module
 * parentAddress: the address of the requesting module
 */
function normalize(name, parentName, parentAddress) {
  return resolvedName;
}

/*
 * load.name the canonical module name
 * load.metadata a metadata object that can be used to store
 *   derived metadata for reference in other hooks
 */
function locate(load) {
  return this.baseURL + '/' + load.name + '.js';
}

/*
 * load.name: the canonical module name
 * load.address: the URL returned from locate
 * load.metadata: the same metadata object by reference, which
 *   can be modified
 */
function fetch(load) {
  return new Promise(function(resolve, reject) {
    myFetchMethod.get(load.address, resolve, reject);
  });
}

/*
 * load.name
 * load.address
 * load.metadata
 * load.source: the fetched source
 */
function translate(load) {
  return load.source;
}

/*
 * load identical to previous hooks, but load.source
 * is now the translated source
 */
function instantiate(load) {
  // an empty return indicates standard ES6 linking and execution
  return;

  // a return value creates a "dynamic" module linking
  return {
    deps: ['some', 'dependencies'],
    execute: function() {
      return loader.newModule({
        some: 'export'
      });
    }
  };
}
```

For a more in-depth overview of creating with custom loaders, some resources are provided below:

* The [System Loader implementation](https://github.com/ModuleLoader/es6-module-loader/blob/master/lib/es6-module-loader.js#L804)
* [ES6 Loader API guide](https://gist.github.com/dherman/7568080)
* [ES6 Module Specification, latest draft](https://people.mozilla.org/~jorendorff/es6-draft.html)
* [Yehuda Katz's essay](https://gist.github.com/wycats/51c96e3adcdb3a68cbc3) (outdated)