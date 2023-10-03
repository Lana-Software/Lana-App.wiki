# About

**Vitest** is a unit test framework that comes from Vite, it's know for being very fast and easy to use. Testing with Vitest is a pretty straight forward process, as you will see in the different code blocks of this document. 


# What you will find here

In this doc you will find practical explanations of Vitest testing and it's different functionalities. All the explanations bellow will be based on a example vue component called **"Calculator"**, this imaginary component has two exported functions ``sum()`` and ``multiply()``, we want to test that the output of these functions is correct.

```js
// Calculator.vue
export function sum(num1, num2) {
    let result = num1 + num2;
    return result
}

export function multiply(num1, num2) {
    let result = num1 * num2;
    return result
}
```

> Although here we use a vue component as example (which is how Vitest was implemented in this project), the examples given in this doc can be applied to **any js file** therefore to any project.

<hr>

# Start testing

First step to start testing is to create a new file and name it following the structure ``{componentName}.test.js``. In this file we will import the basic Vitest methods required to test, as well as the functions that will be tested, from the Calculator module.

```js
// calculator.test.js
import { test, describe, expect } from "vitest";
import { sum, multiply } from "./Calculator.vue";
```
<br>

Now let's review the basic methods and how to use them:

### ``test()`` or ``it()``

To build a test we use the ``test()`` method, or it's alias, the ``it()`` method, these methods receive the test name (1st parameter), and a function (2nd parameter) that contains the expectations/validations we want to make, these expectations are defined with ``expect()``.

> Notice how the tests structure and syntax is very intuitive, it's kinda like writing in English! 

```js
// calculator.test.js
import { test, expect } from "vitest";
import { sum, multiply } from "./Calculator.vue";

test('adds 5 to 5 to equal 10', () =>{
    // Test that the function's output is 10
    expect(sum(5,5)).toEqual(10);
});

test('multiplies 5 by 3 to equal 15', () =>{
    // Tests that the function's output is 15
    expect(multiply(5,3)).toEqual(15);
});
```

### ``describe()``

Now to organize our tests better we can wrap them in different suites (a suite is a set/group of related tests) with the ``describe()`` method, think of it as if we were describing different functionalities of our component. ``describe()`` receives a name for the suite (1st parameter), and a function containing the different tests (2nd Parameter).

```js
import { describe, test, expect } from "vitest";
import { sum, multiply } from "./Calculator.vue";

describe('Addition', () => {
    test('adds 5 to 5 to equal 10', () =>{
        // Test that the function's output is 10
        expect(sum(5,5)).toEqual(10);
    });
});

describe('Multiplication', () => {
    test('multiplies 5 by 3 to equal 15', () =>{
        // Tests that the function's output is 15
        expect(multiply(5,3)).toEqual(15);
    });
});
```

## Executing our tests

Now we're all set, and we can run our tests with ``npm vitest {TestName}``, if no test name is given then it looks for all tests and runs them. 
Default output will look something like this:

```node
//Console Output
 ✓ src/components/tests/calculator.test.js (2)

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Start at  21:00:00
   Duration  45ms

 PASS
```

It is recommended that you set up a script in your ``package.json`` file, so that you can run tests easier:

> Setting up this script will come more in handy when using [cli options](#).

```js
// package.json
"scripts": {
    "test": "vitest"
  }
```

Now you can simply do ``npm run test`` to run your tests.

<hr>

## Configuration

### Handling reports

If we want a more detailed report we can modify the ``reporters`` property in the config file (same config file as vite), there are a lot of different options, the most used ones are ``basic (default)``, ``verbose``, ``dot``, ``junit`` and ``html``. Take a look at how each of them prints the tests result, and pick the one that better suits your needs (head [here](https://vitest.dev/config/#reporters) for additional options and more info).

<details>
<summary>Options</summary>

```node
// 'verbose' - keeps the full task tree visible (recommended)

 ✓ src/components/tests/CalculatorTest.test.js (2)
   ✓ Calculator (2)
     ✓ adds 5 to 5 to equal 10
     ✓ multiplies 5 by 3 to equal 15

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Start at  21:00:00
   Duration  45ms
```

```node
// 'dot' - shows each task as a single dot

··

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Start at  21:00:00
   Duration  45ms
```

```node
// 'json' - gives a simple JSON summary

{
  "numTotalTestSuites": 2,
  "numPassedTestSuites": 2,
  "numFailedTestSuites": 0,
  "numPendingTestSuites": 0,
  "numTotalTests": 2,
  "numPassedTests": 2,
  "numFailedTests": 0,
  "numPendingTests": 0,
  "numTodoTests": 0,
  "startTime": 1695963854571,
  "success": true,
  "testResults": [
    {
      "assertionResults": [
        {
          "ancestorTitles": [
            "",
            "Calculator"
          ],
          "fullName": " Calculator adds 5 to 5 to equal 10",
          "status": "passed",
          "title": "adds 5 to 5 to equal 10",
          "duration": 4,
          "failureMessages": []
        },
        {
          "ancestorTitles": [
            "",
            "Calculator"
          ],
          "fullName": " Calculator multiplies 5 by 3 to equal 15",
          "status": "passed",
          "title": "multiplies 5 by 3 to equal 15",
          "duration": 1,
          "failureMessages": []
        }
      ],
      "startTime": 1695963856134,
      "endTime": 1695963856139,
      "status": "passed",
      "message": "",
      "name": "C:/App/src/components/tests/CalculatorTest.test.js"
    }
  ]
}
```

> 'html' - outputs HTML report based on [@vitest/ui](https://vitest.dev/guide/ui.html) (pretty cool option ngl)
>
><img src="https://github.com/Lana-Software/Lana-App/assets/110570465/9cf6575e-ec56-4bd7-9bd6-46dcd48414b8" width="700px">

</details>

And if we want to have both the detailed html ui report in the browser, and the console report we can simply run the test like ``npm run vitest --ui``, no need to set a ``reporters`` parameter.



