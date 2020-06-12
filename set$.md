Sets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [set], [set$].<br>
> Similar: [get], [set], [remove].

```javascript
object.set$(x, k, v);
// x: an object (updated)
// k: key
// v: value
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.set$(x, 'b', 40);
// { a: 2, b: 40, c: 6, d: 8 }

x;
// { a: 2, b: 40, c: 6, d: 8 }

var x = {a: 2, b: 4, c: 6, d: 8};
object.set$(x, 'd', 80);
// { a: 2, b: 4, c: 6, d: 80 }
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-object/set-update
[:package:]: https://www.npmjs.com/package/@extra-object/set-update
[:moon:]: https://www.npmjs.com/package/@extra-object/set-update.min
[:ledger:]: https://unpkg.com/@extra-object/set-update/
[set]: https://github.com/nodef/extra-object/wiki/set
[set$]: https://github.com/nodef/extra-object/wiki/set$
[get]: https://github.com/nodef/extra-object/wiki/get
[remove]: https://github.com/nodef/extra-object/wiki/remove
[:vhs:]: https://asciinema.org/a/338773
