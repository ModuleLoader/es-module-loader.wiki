(work in progress)

### Extension Invariants

When using a loader to do a build, it is often necessary to clone a loader entirely. 

This is done with:

```javascript
  var clonedLoader = new Loader(existingLoader);
```

In order for this clone to work out, extensions have to be written to carefully scope uniquely to the loader through the `this` binding.

These rules involve:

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