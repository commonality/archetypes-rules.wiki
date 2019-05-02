> <img height="30" width="30" src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.3.0/svg/info.svg"> In Boolean logic (and **archetypes-rules**), anything that has a truth-value is called a Proposition.

## How Propositions are normally used in source code

We use Propositions all the time in source code. **A variable with a Boolean value is a Proposition:**

```js
const socratesIsHuman = true
```

Because `socratesIsHuman` has a Boolean value, it's a Proposition.

## How to use Propositions with **archetype-rules**

We explicitly declare Propositions in **archetypes-rules**:

```js
const { Proposition } = require('archetypes-rules')

const proposition = new Proposition(
  'socrates-is-human',
  true)

console.log(proposition.toString())
// =>
// (Proposition statement = 'socrates-is-human', value = true)

console.log(JSON.stringify(proposition, null, '  '))
// =>
// {
//   "name": "socrates-is-human",
//   "type": "archetypes.rules.Proposition",
//   "value": true
// }
```

## How to evaluate Propositions

### Logical AND

**archetypes-rules** would express the following source code...

```js
const humansAreMortal = true
const socratesIsHuman = true

const result = (humansAreMortal && socratesIsHuman)
```

...like this:

```js
const { Proposition } = require('archetypes-rules')

const humansAreMortal = new Proposition('humans-are-mortal', true)
const socratesIsHuman = new Proposition('socrates-is-human', true)

const proposition = humansAreMortal.and(socratesIsHuman)

console.log(proposition.toString())
// =>
// Proposition name = (humans-are-mortal AND socrates-is-human), value = true
```

### Logical OR

```js
const p = new Proposition('p', true)
const q = new Proposition('q', false)

const proposition = p.or(q)

console.log(proposition.toString())
// => Proposition name = (p OR q), value = true
```

### Logical NOT

```js
const p = new Proposition('p', true)

const proposition = p.not()

console.log(proposition.toString())
// => Proposition name = (NOT p), value = false
```

### Logical XOR

```js
const p = new Proposition('p', true)
const q = new Proposition('q', false)

const proposition = p.xor(q)

console.log(proposition.toString())
// => Proposition name = (p XOR q), value = true
```

[octicon-info]: https://cdnjs.cloudflare.com/ajax/libs/octicons/8.3.0/svg/info.svg