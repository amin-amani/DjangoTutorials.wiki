## installing node js on ubuntu
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
source ~/.bashrc
nvm list-remote
nvm install v14.10.0

```
## installing framework
```
npm i jest-cli -g
npm i --save-dev jest babel-jest @babel/preset-env
```
## Configuration
create file `jest.config.js` with the following content:
```
// Sync object
/** @type {import('@jest/types').Config.InitialOptions} */
const config = {
    verbose: true,
    transform: {
    "^.+\\.jsx?$": "babel-jest"
  },
  };
  
  module.exports = config;
  
  // Or async function
  module.exports = async () => {
    return {
      verbose: true,
    };
  };
```
create a babel.config.json file with the following:
```
{
  "presets": ["@babel/preset-env"]
}
```
## Writing tests
create test case  like `{yourfilename}.test.js`

Sample `code.js`:
```
function calcAdd(x,y)
{
return x+y
}
```
Sample `code.test.js`
```
/**
 * @jest-environment jsdom
 */
import { calcAdd } from "./code";
test("Add Function", () => {
  expect(calcAdd(1, 3)).toBe(4);
});
```
or
```
describe("function a", () => {
  it("should return expected value", () => {
    expect(calcAdd(1, 3)).toEqual(4);
  });
});
```
[reference](https://how-to.dev/how-to-set-up-jest-for-es-module)
## Run
to start test use this command:
```
jest
```
important notes:

To work with HTML elements inside the test use the following notation on the top of test file

```
@jest-environment jsdom
```

ref:

[Reference](https://github.com/facebook/jest/issues/9395#issuecomment-583799300)

https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04

https://jestjs.io/docs/next/configuration

https://www.freecodecamp.org/news/how-to-start-unit-testing-javascript/