## General Format
```
fetch(url)
    .then((response) => {
      return response.json();
    })
    .then((data) => {// do something with the data})
```

## Fetch()
Fetch is a JavaScript web API that allows us to make network requests.
The Fetch API allows us to request resources across the network, process the resources we request, and return these resources to the browser asynchronously. This is all illustrated in the diagram below:
![](https://storage.googleapis.com/zingchart-blog/zing-content/2017/12/fetch-diagram-1.png)

## Promises
Fetch returns a promise by design. A promise is a callback function that is attached or returned from an existing function. Promises can be chained together using the ```.then()``` method. Promises also handle errors in a more efficient way than the traditional callback. Promises allow you to chain an error handling ```catch()``` just once. This catch will check and catch errors in every part of promise chain and help us respond accordingly.


![](https://storage.googleapis.com/zingchart-blog/zing-content/2017/12/promises.png)

Before initializing the Fetch API, we must first define our request parameters. These parameters will give Fetch information about the network request we want to make. We will store our parameters in an object variable named requestParams.

```
const fetchParams = {
  method: 'GET',
  mode: 'cors'
};
```

Method refers to the type of network request we want to make. This can be any of the normal HTTP verbs like GET, POST, etc. 
Mode also refers to the type of network request being made. However, this time we will specify if we are fetching resources within our own domain or cross-origin from another domain. 

The following returns a promise by default:
```const fetchParams = {
  method: 'GET',
  mode: 'cors'
};

const url = "https://swapi.co/api/people/";

fetch(url, fetchParams)
```
We can chain a ```.then()``` to the function, which returns a response object. We then pass this response object as a parameter in the callback function.

```

fetch(url, fetchParams)
  .then(res => {
    if (!res.ok) {
      throw new TypeError(res.statusText);
    }
  })

```

## Code demo
The following code makes fetches the names and age of Star Wars characters:
```

const fetchParams = {
  method: "GET",
  mode: "cors",
  cache: "default"
};

const url = "https://swapi.co/api/people/";

fetch(url, fetchParams)
  .then(res => {
    if (!res.ok) {
      throw new Error(res.statusText);
    }
    return res.json();
  })
  .then(data => {
    const characters = data.results;
    let characterData = [];
    characters.forEach(function(character) {
      characterData.push([character.name, parseInt(character.height)]);
    });

```

# Throttling and Debouncing
Throttling is a pattern that we can limit the times it fires an event. So, no matter how many times the user can trigger this, it executes only once in a specific time interval.

Debounce limits the times an event fires. The difference is with this technique, no matter how many times the user fires the event, the function will be executed only after a specific time after the last fired.
Example of Debouncing:

```
let timeout;
var debounce = function(func, delay) {
  clearTimeout(timeout);

  timeout = setTimeout(func, delay);
};
```

Example of Throttling:

```
let timeout;
const throttle = (func, limit) => {
  if (!timeout) {
    func();
    timeout = setTimeout(function() {
      timeout = undefined;
    }, limit);
  }
};
```


### References:
https://blog.zingsoft.com/how-to-make-a-chart-using-fetch-rest-apis/
https://www.digitalocean.com/community/tutorials/how-to-use-the-javascript-fetch-api-to-get-data