Picks an arbitrary subobject. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
object.subobject(x, [n], [r]);
// x: an object
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.subobject(x);
// { a: 1 }

object.subobject(x, 3, 0.3);
// { a: 1, b: 2, d: 4 }

object.subobject(x, 2, 0.3);
// { b: 2, d: 4 }
```

### references

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[:running:]: https://npm.runkit.com/@extra-object/subobject
[:package:]: https://www.npmjs.com/package/@extra-object/subobject
[:moon:]: https://www.npmjs.com/package/@extra-object/subobject.min
[:ledger:]: https://unpkg.com/@extra-object/subobject/
[subobject]: https://github.com/nodef/extra-object/wiki/subobject
[subobjects]: https://github.com/nodef/extra-object/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-object/wiki/isSubobject
[:vhs:]: https://asciinema.org/a/338779
