# From `map` to `flatMap` in JavaScript

Suppose a function returns three copies of its input. Feed it a list of numbers. Do you want a list of groups, or a single list of numbers? The difference is visible in one line of output.

```js
const echo = n => x => Array(n).fill(x)
const values = [1, 2, 3]

console.log(values.map(echo(3)))     // [[1,1,1], [2,2,2], [3,3,3]]
console.log(values.flatMap(echo(3))) // [1,1,1,2,2,2,3,3,3]
```

These notes explore function composition, functors and monads through small examples. Copy each code block separately into a recent Node.js REPL. The examples need no packages or network calls.

### Predict the brackets

What would `[2].flatMap(n => [[n, n]])` return? Write down your answer before trying it.

<details>
<summary>Check the shape one step at a time</summary>

| Expression | Result |
| --- | --- |
| `[2].map(n => [[n, n]])` | `[[[2, 2]]]` |
| `[2].flatMap(n => [[n, n]])` | `[[2, 2]]` |

If you wrote `[2, 2]`, draw one box for each pair of brackets in the first row. Remove just the grouping introduced by the callback’s outer array. One pair of values still travels together. That remaining pair determines what the next function receives.

</details>

## 1. Preserve the shape

A function from `a` to `b` can be lifted to work on a container. In Haskell notation, `fmap :: (a -> b) -> f a -> f b`. For a JavaScript array, `map` applies the callback to each present element and returns a new array.

![Composition of ordinary functions](composingFunctions.png)
![Mapping functions inside a context](composingFunctors.png)

A functor preserves identity and composition. For pure functions of a single argument, mapping an identity function preserves the values. Mapping `g` followed by `f` gives the same values as mapping their composition once.

```js
const assert = require("node:assert/strict")
const nums = [0, 2, 20]
const g = n => n + 1
const f = n => n * 2

assert.deepEqual(nums.map(x => x), nums)
assert.deepEqual(nums.map(g).map(f), nums.map(x => f(g(x))))
```

![Functor identity and composition laws](functorLaws.png)

The single-argument condition matters. Array callbacks also receive the index and the source array. A callback that inspects those extra arguments can distinguish the two pipelines.

## 2. Build a small container

Here `Identity` wraps one value. Its `map` method returns a fresh wrapper, so a second transformation can use the same interface. Currying `map` lets us reuse `doubleEach` on either an array or a wrapper.

```js
const Identity = value => ({
  value,
  map: fn => Identity(fn(value))
})
const map = fn => container => container.map(fn)
const doubleEach = map(n => n * 2)

console.log(doubleEach(Identity(4)).value) // 8
console.log(doubleEach([4]))               // [8]
```

## 3. Compose functions that already return a container

The earlier `echo` function has the shape `a -> Array(a)`. Calling `map` places each returned array inside the outer array. Calling `flatMap` removes one level. This ability to chain container-producing functions is the motivation for monadic composition.

![How a nested result changes the next function’s input](monadBridge.png)
![Comparison of map and flatMap](monadChart.png)

In an asynchronous example, a function checking permissions needs the resolved user. Calling it directly on a pending promise would inspect the wrong object. Use `then` to pass the resolved value along.

```js
const getUserById = async id => id === 3 ? { role: "Author" } : null
const canWrite = async user => user?.role === "Author"
const composePromises = (f, g) => x => g(x).then(f)
const allowed = composePromises(canWrite, getUserById)

Promise.all([allowed(3), allowed(7)]).then(console.log) // [true, false]
```

Here a missing user resolves to `null` and the permission check returns `false`. If the lookup rejects, the rejection propagates through `then`. These examples illustrate chaining. Establishing the mathematical laws for any particular implementation requires a separate argument.
