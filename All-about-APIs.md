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

### References:
https://blog.zingsoft.com/how-to-make-a-chart-using-fetch-rest-apis/