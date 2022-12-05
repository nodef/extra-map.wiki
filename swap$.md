Exchange two values.

> Alternatives: [swap], [swap$].<br>
> Similar: [get], [set], [swap], [remove].

<br>

```javascript
function swap$(x, k, l)
// x: a map (updated)
// k: a key
// l: another key
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.swap$(x, 'a', 'b');
// → Map(4) { 'a' => 2, 'b' => 1, 'c' => 3, 'd' => 4 }

x;
// → Map(4) { 'a' => 2, 'b' => 1, 'c' => 3, 'd' => 4 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.swap$(x, 'a', 'd');
// → Map(4) { 'a' => 4, 'b' => 2, 'c' => 3, 'd' => 1 }
```

<br>
<br>


## References

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)


[swap]: https://github.com/nodef/extra-map/wiki/swap
[swap$]: https://github.com/nodef/extra-map/wiki/swap$
[get]: https://github.com/nodef/extra-map/wiki/get
[set]: https://github.com/nodef/extra-map/wiki/set
[remove]: https://github.com/nodef/extra-map/wiki/remove
