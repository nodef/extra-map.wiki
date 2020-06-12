Gets object without given keys. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [rejectAt], [rejectAt$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
object.rejectAt$(x, ks);
// x:  an object (updated)
// ks: keys
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.rejectAt$(x, ['a', 'c', 'e']);
// { b: 2, d: 4 }

x;
// { b: 2, d: 4 }

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.rejectAt$(x, ['b', 'd']);
// { a: 1, c: 3, e: 5 }
```

### references

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [array_filter: PHP](https://www.php.net/manual/en/function.array-filter.php)
- [_.remove: lodash](https://lodash.com/docs/4.17.15#remove)
- [_.without: lodash](https://lodash.com/docs/4.17.15#without)
- [_.compact: lodash](https://lodash.com/docs/4.17.15#compact)
- [_.pull: lodash](https://lodash.com/docs/4.17.15#pull)
- [_.pullAll: lodash](https://lodash.com/docs/4.17.15#pullAll)
- [_.pullAllBy: lodash](https://lodash.com/docs/4.17.15#pullAllBy)
- [_.pullAllWith: lodash](https://lodash.com/docs/4.17.15#pullAllWith)
- [Array.filter: sugarjs](https://sugarjs.com/docs/#/Array/filter)
- [Array.exclude: sugarjs](https://sugarjs.com/docs/#/Array/exclude)
- [Array.compact: sugarjs](https://sugarjs.com/docs/#/Array/compact)
- [array-tools.where: @75lb](https://www.npmjs.com/package/array-tools)

[:running:]: https://npm.runkit.com/@extra-object/reject-at-update
[:package:]: https://www.npmjs.com/package/@extra-object/reject-at-update
[:moon:]: https://www.npmjs.com/package/@extra-object/reject-at-update.min
[:ledger:]: https://unpkg.com/@extra-object/reject-at-update/
[rejectAt]: https://github.com/nodef/extra-object/wiki/rejectAt
[rejectAt$]: https://github.com/nodef/extra-object/wiki/rejectAt$
[map]: https://github.com/nodef/extra-object/wiki/map
[reduce]: https://github.com/nodef/extra-object/wiki/reduce
[filter]: https://github.com/nodef/extra-object/wiki/filter
[filterAt]: https://github.com/nodef/extra-object/wiki/filterAt
[reject]: https://github.com/nodef/extra-object/wiki/reject
[:vhs:]: https://asciinema.org/a/338763
