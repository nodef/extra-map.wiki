Pick an arbitrary subset.

> Similar: [randomSubset], [subsets], [isSubset].

<br>

```javascript
function randomSubset(x, n, fr)
// x:  a map
// n:  number of entries [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.randomSubset(x);
// → Map(2) { 'b' => 2, 'c' => 3 }

map.randomSubset(x, 3);
// → Map(3) { 'a' => 1, 'b' => 2, 'd' => 4 }

map.randomSubset(x, 2);
// → Map(2) { 'b' => 2, 'd' => 4 }
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)


[randomSubset]: https://github.com/nodef/extra-map/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-map/wiki/subsets
[isSubset]: https://github.com/nodef/extra-map/wiki/isSubset
