When compiling ES6 modules to ES5, the Traceur `instantiate` output generates something like the following:

```javascript
  import { p as q } from './dep';
 
  var s = 'local';
  
  export function func() {
    return q;
  }

  export class C {
  }
```

->

```javascript
  System.register(['./dep'], function(deps) {
    var s, C;
    var func = function func() {
      // every occurrence of `q` in scope replaced with the live binding
      return deps['./dep']['p'];
    }
    return {
      exports: {
        get C() {
          return C;
        },
        set C(val) {
          C = val;
        },
        get func() {
          return func;
        },
        set func(val) {
          func = val;
        }
      },
      execute: function() {
        s = 'local';
        C = $traceurRuntime.createClass(...);
      }
    }
  });
```

The initial function sets up all the bindings, and the execution is entirely separated from this process. All of the modules in the tree first run this first function setting up all the bindings. Then we separately run all the execution functions left to right from the bottom of the tree ending at circular references.

Functions and variables get hoisted into the declaration scope. Note that classes are let bindings with a temporal dead zone, so they remain in the execute scope. Ideally these let bindings should throw which is an optimization that should be made.

Setters are used so that bindings can be updated as well.

There is also support for `export *` using the `exportStar: ['moduleName']` property on the return object.