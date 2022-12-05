Pick an arbitrary key.

> Similar: [randomKey], [keys], [has].

<br>

```javascript
function randomKey(x, fr)
// x:  a map
// fr: random number generator ([0, 1))
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.randomKey(x);
// → 'c'

map.randomKey(x);
// → 'b'
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomKey]: https://github.com/nodef/extra-map/wiki/randomKey
[keys]: https://github.com/nodef/extra-map/wiki/keys
[has]: https://github.com/nodef/extra-map/wiki/has
