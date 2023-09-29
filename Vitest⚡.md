## About

Vitest is a unit test framework that comes from Vite, it's know for being very fast and easy to use.

### 1. Start testing

Vitest tests structure is pretty self explanatory. 

For the next example picture a component called "Calculator", in this component we have two exported functions ``sum()`` and ``multiply()``

```js
// Calculator Component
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


describe('Multiplier'
    it('multiplies 5 * 2 to equal 10', () => {
      expect(5*2).toBe(10)
    })
```

Output would look something like this:

```node
 ✓ src/components/tests/stories.test.js (3)
   ✓ Calculator (1)
   ✓ suma

 Test Files  1 passed (1)
      Tests  3 passed (3)
   Start at  18:54:33
   Duration  183ms
```


