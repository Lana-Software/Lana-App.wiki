## About

Vitest is a unit test framework that comes from Vite, it's know for being very fast and easy to use.

## Start testing

Vitest tests structure is pretty easy to read as well as self explanatory, as an example we will write a simple test. For this example picture a component or js file called "Calculator", in this component/file we have two exported functions ``sum()`` and ``multiply()``, we will test that the output of these functions is correct.

```js
// Calculator Component or js file
export function sum(num1, num2) {
    let result = num1 + num2;
    return result
}

export function multiply(num1, num2) {
    let result = num1 * num2;
    return result
}
```

First step to test these functions is to create a new file and name it, following the structure ``{TestName}.test.js``, this will be our test. In this file we will import the functions from the Calculator module as well as the vitest methods we are going to use.

```js
// CalculatorTest.test.js
import { test, describe, it, expect } from "vitest";
import { sum, multiply } from "./Calculator.vue";
```

<hr>

Now there is (and by 'there is' i mean 'i know') two ways in which we can do our tests, first one would be using the regular ``test()`` method for each function, defining a description for the test (1st parameter), and then defining the asserts/validations we wanna make (2nd parameter) with ``expect()``.

> Notice how the tests structure and syntax is very intuitive, it's kinda like writing in english!. 
```js
// CalculatorTest.test.js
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

Or we can use ``describe()`` method, which works as if we were describing the characteristics of an object, we define a name for what we are testing (1st paramenter), in this case "Calculator", and then we define the different tasks it should do (second parameter) with ``it()``, each one with it's own asserts.

```js
import { describe, it, expect } from "vitest";
import { sum, multiply } from "./Calculator.vue";

describe('Calculator', () => {
    it('adds 5 to 5 to equal 10', () =>{
        // Test that the function's output is 10
        expect(sum(5,5)).toEqual(10);
    });

    it('multiplies 5 by 3 to equal 15', () =>{
        // Tests that the function's output is 15
        expect(multiply(5,3)).toEqual(15);
    });
});
```

Now that we're all set we can run our test with ``npm vitest {TestName}``. Default output will look something like this:

```node
//Console Output
 ✓ src/components/tests/CalculatorTest.test.js (2)

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Start at  21:00:00
   Duration  45ms

 PASS
```

<hr>

## Handling reports

If we want a more detailed report we can modify the ``reporters`` property in the config file (same config file as vite), there are a lot of different options, the most used ones are ``basic (default)``, ``verbose``, ``dot``, ``junit`` and ``html``. Take a look at how each of them prints the tests result, and pick the one that better suits your needs (head [here](https://vitest.dev/config/#reporters) for additional options and more info).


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


And if we want to have both the detailed html ui report in the browser, and the console report we can simply run the test like ``npm run vitest --ui``, no need to set a ``reporters`` parameter.


