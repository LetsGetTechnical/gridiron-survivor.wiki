
# By Mai Vang - github: [@vmaineng](https://github.com/vmaineng)

## Purpose

Show examples of how this will simplify testing - React Testing Library vs Jest

## Background Info

![Test Pyramid](https://github.com/LetsGetTechnical/gridiron-survivor/assets/66279068/51166bee-f57a-4cce-b08b-3221e02ddda1)

Testing code is important to validate the functions
are doing what we intended them to do

Three types:

1. Unit testing - test individual blocks (class, functions)
2. Integration testing - testing a combination of units and ensuring they work together
3. End to End testing - testing the entire application flow from start to finish (ex: UI to database)

## Requirements

Need a testing library that is:

- Simple to maintain code
- Allows us to trust our code is working the way we intended it to

## Quick Overview - Jest & RTL

Jest is a test runner

React Testing Library is built on top of the DOM Testing Library.

This is an example showing unit testing using Jest and it is testing to see if ‘Hello’ exists in the variable ‘str’ with the toContain matcher.

![Code example of Jest Unit Testing](https://github.com/LetsGetTechnical/gridiron-survivor/assets/66279068/08369fc7-d665-401d-abf0-662e8cd42a70)

This is a unit testing using RTL to test if ‘Hello’ exists in the Greet components. The difference between this test and the last test is that RTL allows us to test using React components, with the helper of `{ render, screen }` from the RTL. In line 6, I’m testing to see if the DOM lists any ‘Hello’ text as I anticipate it should and it does since the test passed below.

![Code example of RTL Unit Testing](https://github.com/LetsGetTechnical/gridiron-survivor/assets/66279068/7c499b51-a95a-4f1b-a215-ad48ff3a567b)

This is an integration test using Jest. We are importing the function fetchData from the starWars file and anticipating a promise to be resolved. As you may noticed in line 5, it is expecting the promise to be resolved to ‘Data from API’ with the help of the resolves matcher.

![Code example of Jest Integration Testing](https://github.com/LetsGetTechnical/gridiron-survivor/assets/66279068/6da8bd71-100e-4ea9-9fe1-6f48d0309e69)

Whereas RTL does not have a resolve matcher. It’s looking for specific DOM elements, which in this case is looking for the text of “Planet data loading…”.

![Code example of RTL Integration Testing](https://github.com/LetsGetTechnical/gridiron-survivor/assets/66279068/ab7f4c3d-4d51-4aa6-b577-74354a22935f)

Overall

Jest and RTL work great together
RTL allows us to work and test with React components and pick out items to test from the DOM elements (b/c of DOM Testing Library) while Jest provides helpful matches to test if it is functioning as it should
This will allow us to pick out and test the React components with the help of RTL and ensure our functions are doing what we anticipated them to do with the help of Jest matches.
Please note if working with Class functions, Jest is used to test

Sources:

[https://testing-library.com/docs/react-testing-library/api](https://testing-library.com/docs/react-testing-library/api)

[https://jestjs.io/docs/asynchronous](https://jestjs.io/docs/asynchronous)

[https://www.softwaretestinghelp.com/jest-testing-tutorial/](https://www.softwaretestinghelp.com/jest-testing-tutorial/)

[https://stackoverflow.com/questions/64342544/test-input-search-box-with-react-testing-library](https://stackoverflow.com/questions/64342544/test-input-search-box-with-react-testing-library)

[https://www.robinwieruch.de/react-testing-library/](https://www.robinwieruch.de/react-testing-library/)

[https://stackoverflow.com/questions/56547215/react-testing-library-why-is-tobeinthedocument-not-a-function](https://stackoverflow.com/questions/56547215/react-testing-library-why-is-tobeinthedocument-not-a-function)

[https://stackoverflow.com/questions/66341449/testing-library-react-vs-jest](https://stackoverflow.com/questions/66341449/testing-library-react-vs-jest)

[https://www.digitalocean.com/community/tutorials/how-to-test-a-react-app-with-jest-and-react-testing-library](https://www.digitalocean.com/community/tutorials/how-to-test-a-react-app-with-jest-and-react-testing-library)