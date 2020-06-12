Deletes an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [remove], [remove$].<br>
> Similar: [get], [set], [remove].

```javascript
object.remove$(x, k);
// x: an object (updated)
// k: key
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.remove$(x, 'b');
// { a: 2, c: 6, d: 8 }

x;
// { a: 2, c: 6, d: 8 }

var x = {a: 2, b: 4, c: 6, d: 8};
object.remove$(x, 'd');
// { a: 2, b: 4, c: 6 }
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-map/remove-update
[:package:]: https://www.npmjs.com/package/@extra-map/remove-update
[:moon:]: https://www.npmjs.com/package/@extra-map/remove-update.min
[:ledger:]: https://unpkg.com/@extra-map/remove-update/
[remove]: https://github.com/nodef/extra-map/wiki/remove
[remove$]: https://github.com/nodef/extra-map/wiki/remove$
[get]: https://github.com/nodef/extra-map/wiki/get
[set]: https://github.com/nodef/extra-map/wiki/set
[:vhs:]: https://asciinema.org/a/338765
