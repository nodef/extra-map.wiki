Deletes an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [remove], [remove$].<br>
> Similar: [get], [set], [remove].

```javascript
object.remove(x, k);
// x: an object
// k: key
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.remove(x, 'b');
// { a: 2, c: 6, d: 8 }

object.remove(x, 'd');
// { a: 2, b: 4, c: 6 }
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-object/remove
[:package:]: https://www.npmjs.com/package/@extra-object/remove
[:moon:]: https://www.npmjs.com/package/@extra-object/remove.min
[:ledger:]: https://unpkg.com/@extra-object/remove/
[remove]: https://github.com/nodef/extra-object/wiki/remove
[remove$]: https://github.com/nodef/extra-object/wiki/remove$
[get]: https://github.com/nodef/extra-object/wiki/get
[set]: https://github.com/nodef/extra-object/wiki/set
[:vhs:]: https://asciinema.org/a/338766
