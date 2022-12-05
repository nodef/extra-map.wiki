Obtain entries not present in another map.

> Alternatives: [difference], [difference$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function difference$(x, y)
// x: a map (updated)
// y: another map
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
var y = new Map([['b', 2], ['d', 4]]);
map.difference$(x, y);
// → Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

x;
// → Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

var x = new Map([['a', 1],  ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
var y = new Map([['b', -2], ['d', -4]]);
map.difference$(x, y);
// → Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)


[union]: https://github.com/nodef/extra-map/wiki/union
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[difference$]: https://github.com/nodef/extra-map/wiki/difference$
