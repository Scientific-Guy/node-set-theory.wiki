# Node Set Theory

A Very brief wrapper for set calculations using Arrays...

# Quick Example

```js
const { union, intersect } = require('node-set-theory');

let set1 = [1, 2, 3];
let set2 = [4, 5, 6];

console.log(intersect(union(set1, set2), set2)); // Returns [ 4, 5, 6 ]
```