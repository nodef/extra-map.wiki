Gives entries of map not present in another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [difference], [difference$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
map.difference$(x, y);
// x: a map (updated)
// y: another map
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
var y = new Map([['b', 2], ['d', 4]]);
map.difference$(x, y);
// Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

x;
// Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
var y = new Map([['b', -2], ['d', -4]]);
map.difference$(x, y);
// Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }
```

### references

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[:running:]: https://npm.runkit.com/@extra-map/difference
[:package:]: https://www.npmjs.com/package/@extra-map/difference
[:moon:]: https://www.npmjs.com/package/@extra-map/difference.min
[:ledger:]: https://unpkg.com/@extra-map/difference/
[union]: https://github.com/nodef/extra-map/wiki/union
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[:running:]: https://npm.runkit.com/@extra-map/difference-update
[:package:]: https://www.npmjs.com/package/@extra-map/difference-update
[:moon:]: https://www.npmjs.com/package/@extra-map/difference-update.min
[:ledger:]: https://unpkg.com/@extra-map/difference-update/
[difference$]: https://github.com/nodef/extra-map/wiki/difference$
[:vhs:]: https://asciinema.org/a/338994
