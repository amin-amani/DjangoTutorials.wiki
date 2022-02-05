installing node js on ubuntu
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
source ~/.bashrc
nvm list-remote
nvm install v14.10.0

```
installing framework
```
npm i jest --save-dev
npm i jest-cli -g
```


create test case  like {yourfilename}.test.js 

create file jest.config.js with the following content

```
// Sync object
/** @type {import('@jest/types').Config.InitialOptions} */
const config = {
    verbose: true,
  };
  
  module.exports = config;
  
  // Or async function
  module.exports = async () => {
    return {
      verbose: true,
    };
  };
```
main.js
```
function calcAdd(x,y)
{
return x+y

}
module.exports = calcAdd;
```

main.test.js
```
/**
 * @jest-environment jsdom
 */
const calcAdd = require("./code");
test("Returns about-us for english language", () => {
    expect(calcAdd(1,3)).toBe(4);
});
```
## Working with modules
if you have modules and `import` and `export` them, jest cannot recognize them, so install `babel`:
```
npm install --save-dev jest @babel/plugin-transform-modules-commonjs
```
add a `.babelrc` to your project and add to it:
```
{
  "env": {
    "test": {
      "plugins": ["@babel/plugin-transform-modules-commonjs"]
    }
  }
}
```
define tests like:
```
describe("function a", () => {
  it("should return expected value", () => {
    expect(calcAdd(1, 3)).toEqual(4);
  });
});
```
[reference](https://how-to.dev/how-to-set-up-jest-for-es-module)

to start test use this command:

```
jest
```
important notes:

To work with HTML elements inside the test use the following notation on the top of test file

@jest-environment jsdom

## Modules Testing
```
npm i --save-dev jest babel-jest @babel/preset-env
```
add the follow to the module.exports in your jest.config.js
```
transform: {
    "^.+\\.jsx?$": "babel-jest"
  },
```
create a babel.config.json file with the following
```
{
  "presets": ["@babel/preset-env"]
}
```
[Reference](https://github.com/facebook/jest/issues/9395#issuecomment-583799300)


ref:

https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04

https://jestjs.io/docs/next/configuration

https://www.freecodecamp.org/news/how-to-start-unit-testing-javascript/