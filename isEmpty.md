Checks if object is empty. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [size], [isEmpty].

```javascript
object.isEmpty(x);
// x: an object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.isEmpty(x);
// false

var x = {};
object.isEmpty(x);
// true
```

### references

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)

[:running:]: https://npm.runkit.com/@extra-object/is-empty
[:package:]: https://www.npmjs.com/package/@extra-object/is-empty
[:moon:]: https://www.npmjs.com/package/@extra-object/is-empty.min
[:ledger:]: https://unpkg.com/@extra-object/is-empty/
[size]: https://github.com/nodef/extra-object/wiki/size
[isEmpty]: https://github.com/nodef/extra-object/wiki/isEmpty
[:vhs:]: https://asciinema.org/a/338744
