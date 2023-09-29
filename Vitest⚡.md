## About

Vitest is a unit test framework that comes from Vite, it's know for being very fast and easy to use.

### 1. Start testing

Vitest tests structure is pretty self explanatory. 

For the next example picture a component called "Calculator", in this component we have two exported functions ``sum()`` and ``multiply()``

```js
// Calculator.vue
export default {
    sum,
    multiply
}

const sum = function sum(num1, num2) {
    result = num1 + num2;
    return result
}

const multiply = function multiply(num1, num2) {
    result = num1 * num2;
    return result
}
```

Now we are going to test the output of these functions, so we create a new file with the structure ``{TestName}.test.js``. In this file we import the functions from the Calculator module, then we assign a name to whatever object we are testing (whole components or exported objects such as functions), with the ``describe()`` method, in this case 'Calculator', we describe what the test should  multiply two numbers, and expect the result

```js
// CalculatorTest.test.js

describe('Multiplier'
    it('multiplies 5 * 2 to equal 10', () => {
      expect(5*2).toBe(10)
    })
```

Output will look something like this:

```node
//Console Output
 ✓ src/components/tests/CalculatorTest.test.js (2)

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Start at  21:40:32
   Duration  45ms
```

If we want a more detailed report we can modify the ``reporters`` property in the config file (same config file as vite), the different options are `` `` `` `` `` `` `` `` `` ``:

```ts
si
```


And if we want an even more detailed report we can run the test like ``vitest --ui`` wich will load up a ui in the browser, with super detailed info about the test:

```node
vitest --ui

```


