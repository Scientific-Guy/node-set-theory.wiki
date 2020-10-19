# Node Set Theory

A Very brief wrapper for set calculations using Arrays...

# Quick Example

```js
const { union, intersect } = require('node-set-theory');

let set1 = [1, 2, 3];
let set2 = [4, 5, 6];

console.log(intersect(union(set1, set2), set2)); // Returns [ 4, 5, 6 ]
```

## Quick Docs

### Installation

You can install node-set-theory through npm. You can use Typescript for it too...

```
npm install node-set-theory
```

In your index file

```js
const set = require('node-set-theory');
```

## Things need to be done

This package is at its extent but has some missing features to be done which you can try to contribute...

- **Only Roster sets**: Yes the point is set builder form and the descriptive form cannot be used here. You can still use Roster form of sets. Example: `[1, 2, 3]`. The second problem with it is that you cannot use `{}` because of the traditional Javascript Arrays `[]` uses this kind of brackets...

- **Advanced Calculations:** This package misses some advanced calculations with set which i don't know myself what are those? Incase if you feel that you know some, try to contribute in github!

- **Representation of null:** So most of the people use `{}` or `∅` to represent null in maths but in this package represents null as `[]` and `null`...

- **Shorthand Operations:** This package misses up lot of shorthand operations like the following. `(A U B) - B`. You have to do `subtract(union(A, B), B)` using this package. So it will be good to give us ideas or contribute in github to make shorthand operations...

- **Universal Sets:** You cannot make like universal sets in this. This is possible to create but because of lack of developers, this feature might come in upcomming periods. Or you can try to contribute this feature!