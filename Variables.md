# Variable <small>extends RuleElement</small>

> [!NOTE]
> A <dfn id="variable">variable</dfn> is a symbol that represents the value of something and can assume any of a set of values.

## 1. new Variable(name, value) <small>constructor</small>

<figure><figcaption>

Table 1: `Variable.prototype.constructor` **parameters**.

</figcaption>

Name | Type | Description
-- | -- | --
name | string | A unique, unambiguous string that expresses intent.
value | * | A JavaScript primitive or Object type.

</figure>

## 2. Methods

### 2.1. equalTo(variable) → {Proposition}

Evaluate whether the current variable's value is the same as another variable's value.

<figure><figcaption>

Table 2.1-1: **Parameters**

</figcaption>

Name | Type | Description
-- | -- | --
variable | Variable | Another variable to be compared.

</figure>

### 2.2. eq()

A convenient alias method for equalTo.

See: Variable.prototype.equalTo

### 2.3. greaterThan(variable) → {Proposition}

Evaluate whether the current Variable's value is greater than another Variable's value.

<figure><figcaption>

Table 2.3-1: **Parameters**

</figcaption>

Name | Type | Description
-- | -- | --
variable | Variable | Another variable to be compared.

</figure>

Returns:
- The result of the quantifier comparision.
Type: Proposition

Variables are essential to most programming languages. For example:

```js
const MEANING_OF_LIFE = 42
```

`MEANING_OF_LIFE` is a variable that has been assigned a `Number` with the value of `42`.

Using **archetypes-rules**, we could express `MEANING_OF_LIFE` like this:

```js
import { ruleElementFactory } from 'archetypes-rules'

const variable = ruleElementFactory.create('MEANING_OF_LIFE', 42)

console.log(variable.toString())
// =>
// NumberVariable name = MEANING_OF_LIFE, value = 42

const INDENT = 2
console.log(JSON.stringify(variable, undefined, INDENT))
/* =>
{
  "name": "MEANING_OF_LIFE",
  "type": "archetypes.rules.NumberVariable",
  "value": 42
}
*/
```

> [!TIP]
>
> `ruleElementFactory` can infer the data-type
> of a value, so it's a good idea to use it whenever you load "raw"
> data.
