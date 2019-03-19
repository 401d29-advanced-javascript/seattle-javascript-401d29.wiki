TDD = Test Driven Development
Advantages: writing tests such as the one below introduce ways on thinking about what can possibly break a function and what refinement might be needed as a result.
It makes tracking down bugs easier.
Writing tests helps ensure that the code is functional and take less time to outrule possibilities for potential causes for bugs because the tests for those special cases have been written.

'use strict'
describe('test driven development sample', () => {
   it('this test is designed to make sure the function it is calling works properly for a specific input', () => {
      let a = 1;
      let b = 2;
      let result = function.add(a + b);
      let expectedOutcome = 3;
      expect(result).toBe(expected);
      console.log('RESULT: ', result);
   });
});

Install Node.js   in the terminal with   
$ sudo apt-get update
$ sudo apt-get install nodejs
$ sudo apt-get install npm             Which is Node Package Manager
$ nodejs -v                            To check which version of Node.js is installed

Install Jest
$ npm install --save-dev jest
$ yarn add --dev jest     (for yarn users)

Now functions can be written in .js files and exported,
required in by file path in order to be tested in a .test.js file