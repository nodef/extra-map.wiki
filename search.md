Finds key of an entry passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

```javascript
object.search(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 2};
object.search(x, v => v === 2);
// 'b'         ^

object.search(x, v => v === 4);
// null
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-object/search
[:package:]: https://www.npmjs.com/package/@extra-object/search
[:moon:]: https://www.npmjs.com/package/@extra-object/search.min
[:ledger:]: https://unpkg.com/@extra-object/search/
[search]: https://github.com/nodef/extra-object/wiki/search
[searchAll]: https://github.com/nodef/extra-object/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-object/wiki/searchValue
[find]: https://github.com/nodef/extra-object/wiki/find
[:vhs:]: https://asciinema.org/a/338769
