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
  System.register(['./dep'], function($__export) {
    var s, C, q;
    function func() {
      return q;
    }
    return {
      setters: [
      // every time a dependency updates an export, 
      // this function is called to update the local binding
      // the setter array matches up with the dependency array above
      function(m) {
        q = m.p;
      }
      ],
      execute: function() {
        // use the export function to update the exports of this module
        $__export('s', s = 'local');
        $__export('C', C = $traceurRuntime.createClass(...));
      }
    };
  });
```

Initial exports and changes to exports are pushed through the setter function, `$__export`. Values of dependencies and changes to dependency bindings are set through the dependency setters, `setters`, corresponding to the `$__export` calls of dependencies.

The initial function sets up all the bindings, and the execution is entirely separated from this process. All of the modules in the tree first run this first function setting up all the bindings. Then we separately run all the execution functions left to right from the bottom of the tree ending at circular references.

Functions and variables get hoisted into the declaration scope. Note that classes are let bindings with a temporal dead zone, so they remain in the execute scope. Ideally these let bindings should throw which is an optimization that should be made.

The setter functions allow bindings to be updated efficiently by the loader, while matching the spec behaviour.