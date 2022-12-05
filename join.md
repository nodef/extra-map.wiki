Join entries together into a string.

<br>

```javascript
function join(x, sep, asc)
// x:   a map
// sep: separator [,]
// asc: associator [=]
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.join(x);
// → 'a=1,b=2,c=3'

map.join(x, ', ', ' => ');
// → 'a => 1, b => 2, c => 3'
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
