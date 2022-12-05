Set value at path in a nested map.

> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function setPath$(x, p, v)
// x: a nested map (updated)
// p: path
// v: value
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 2], ['b', 4], ['c', 6]]);
var y = new Map([['x', x], ['e', 10], ['f', 12]]);
map.setPath$(y, ['e'], 100);
// → Map(3) {
// →   'x' => Map(3) { 'a' => 2, 'b' => 4, 'c' => 6 },
// →   'e' => 100,
// →   'f' => 12
// → }

y;
// → Map(3) {
// →   'x' => Map(3) { 'a' => 2, 'b' => 4, 'c' => 6 },
// →   'e' => 100,
// →   'f' => 12
// → }

map.setPath$(y, ['x', 'b'], 40);
// → Map(3) {
// →   'x' => Map(3) { 'a' => 2, 'b' => 40, 'c' => 6 },
// →   'e' => 100,
// →   'f' => 12
// → }

map.setPath$(y, ['x', 'b', 'c'], 60);
// → Map(3) {  (no effect)
// →   'x' => Map(3) { 'a' => 2, 'b' => 40, 'c' => 6 },
// →   'e' => 100,
// →   'f' => 12
// → }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))


[setPath$]: https://github.com/nodef/extra-map/wiki/setPath$
[get]: https://github.com/nodef/extra-map/wiki/get
[remove]: https://github.com/nodef/extra-map/wiki/remove
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[getPath]: https://github.com/nodef/extra-map/wiki/getPath
[removePath$]: https://github.com/nodef/extra-map/wiki/removePath$
[set]: https://github.com/nodef/extra-map/wiki/set
