This library provides the `Storage` class, dedicated to the [Web Storage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) access.

```haxe
import webstorage.Storage;

function main() {
  final localStorage = Storage.local();

  localStorage.set("foo", "bar");
  trace(localStorage.get("foo")); // "bar"

  localStorage.setObject("foo", {baz: "qux"});
  trace(localStorage.getObject("foo")); // {baz: "qux"}
}
```

The `Storage` class provides two entry static methods:

- `local()`: returns a wrapper around the local storage.
- `session()`: returns a wrapper around the session storage.

The returned instance has the following API:  
**TODO**