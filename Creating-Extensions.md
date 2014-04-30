(work in progress)

### Extension Branding

When adding extensions to a loader, it can be useful to be able to tell which extensions have been applied.

Also when using a loader to do a build, it is often necessary to clone a loader entirely. By knowing the extensions applied to a loader, we can easily then create many loader instances with the same loading extension behaviour.

In order for the above to work out, we need an agreed **extension convention** between extensions to play nicely with these ideas.

The currently suggested form for extensions is:

```javascript
function myExtension(loader) {
  // add the extension to the list of extensions applied
  loader.extensions = loader.extensions || [];
  loader.extensions.push(myExtension);
  
  // now apply the extension
  loader.normalize = function() {
  }
}
```