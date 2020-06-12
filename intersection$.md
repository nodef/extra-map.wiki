Gives entries present in both maps. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [intersection], [intersection$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
map.intersection$(x, y, [fn]);
// x:  a map (updated)
// y:  another map
// fn: combine function (a, b)
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
var y = new Map([['b', 20], ['c', 30], ['e', 50]]);
map.intersection$(x, y);
// Map(2) { 'b' => 2, 'c' => 3 }

x;
// Map(2) { 'b' => 2, 'c' => 3 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.intersection$(x, y, (a, b) => b);
// Map(2) { 'b' => 20, 'c' => 30 }
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)

[:running:]: https://npm.runkit.com/@extra-map/intersection
[:package:]: https://www.npmjs.com/package/@extra-map/intersection
[:moon:]: https://www.npmjs.com/package/@extra-map/intersection.min
[:ledger:]: https://unpkg.com/@extra-map/intersection/
[union]: https://github.com/nodef/extra-map/wiki/union
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[:running:]: https://npm.runkit.com/@extra-map/intersection-update
[:package:]: https://www.npmjs.com/package/@extra-map/intersection-update
[:moon:]: https://www.npmjs.com/package/@extra-map/intersection-update.min
[:ledger:]: https://unpkg.com/@extra-map/intersection-update/
[intersection$]: https://github.com/nodef/extra-map/wiki/intersection$
[:vhs:]: https://asciinema.org/a/339016
