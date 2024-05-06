A short reminder on how to export data from a vanilla JavaScript file to be used in a much larger development. 
In the JS file named: trial.js:
```
const out = "Hello World";
export default out;
```

In the react file:
```
import out from "./trial"

console.log(out)
// Hello world
```