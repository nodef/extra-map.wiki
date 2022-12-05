Pick an arbitrary entry.

> Similar: [randomEntry], [entries], [hasEntry].

<br>

```javascript
function randomEntry(x, fr)
// x:  a map
// fr: random number generator ([0, 1))
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.randomEntry(x);
// → [ 'c', 3 ]

map.randomEntry(x);
// → [ 'b', 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomEntry]: https://github.com/nodef/extra-map/wiki/randomEntry
[entries]: https://github.com/nodef/extra-map/wiki/entries
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
