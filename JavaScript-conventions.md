### Generic
* 1 tab – voor indentation.
* Single quotes voor strings
* Geen ongebruikte variabelen of functies
* Gebruik waar nodig  comments
* Vermijd het gebruik van semicolons aan het einde van een code regel

### Preferred coding style
Gebruik een vaste indeling van code per [scope](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/README.md) en maak daarbij gebruik van het JavaScript principe [hoisting](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/ch5.md#when-can-i-use-a-variable):

```js
// 1. declare all variables for the specific scope



// 2. all code logic



// 3. function declarations 

```

### Use template literals where possible instead of string concatenation
> Template literals are a way to create strings in JavaScript using backticks (`` ` ``) instead of regular quotes. They make it easier to include variables and expressions in a string without using string concatenation (``+``).

1. use backticks for strings with variables or expressions

```JavaScript

// Bad
const name = 'Bob';
const message = 'Hello ' + name + ', welcome!';

// Good
const name = 'Bob';
const message = `Hello ${name}, welcome!`;
```

2. Use template literals for dynamic expressions:

```JavaScript
const user = 'Alice';
const items = 5;

// Bad
const summary = user + ' has ' + items + ' items in their cart.';

// Good
const summary = `${user} has ${items} items in their cart.`;
```

Source: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals

# Object destructuring

### Use object destructuring when assigning object properties:
> The destructuring syntax is a JavaScript syntax that makes it possible to unpack values from arrays, or properties from objects, into distinct variables.

```JavaScript

// Bad
const name = person.name;
const age = person.age;

// Good
const { name, age } = person;

```

```HTML
<!-- Bad -->
<h2>{person.name}</h2>
<p>{person.age}</p>

<!-- Good -->
<h2>{name}</h2>
<p>{age}</p>

```
Source: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring


## When to use const, let and var
Always use `const` unless you need to reassign the variable.

###  Use `const` by default
> Use `const` for all variables that should not be reassigned. This makes the code more predictable and prevents accidental modifications.

```js

// example
const MAX_USERS = 100;
const apiUrl = "https://example.com/api";

// Bad
var message = "Hello";

// Good
const message = "Hello";
```

### Use `let` when reassignment is necessary
> Use `let` only when the value of the variable changes after initialization.

```js
// Bad
const count = 0;
count = 1; // Error: Assignment to constant variable

// Good
let count = 0;
count = 1;

```

### Avoid using `var`
> `var` has function scope and can be redeclared, which can lead to unexpected bugs due to hoisting. Avoid using it unless necessary.

```js
// Bad
var name = "Alice";

// Good
const name = "Alice";
```

### Extra considerations

**Use `const` for objects and arrays, even if their contents change**  
The reference remains the same but properties or elements can be modified.

```js
const user = { name: "John" };
user.age = 25; // Allowed

const numbers = [1, 2, 3];
numbers.push(4); // Allowed
```