# Welcome to my first Wiki
This is a quick walkthrough to getting finance data from two free providers Finnhub and AlphaVantage and the installation process to use Vanilla JS to get the needed data on the console, the highlight is on the problems you can encounter when using NodeJS to make API calls for the first time.

First make sure you have NodeJS installed
```
npm i node
```

## Finnhub
To financial data from finnhub you want to get an API key by creating an account in their website. After getting the api key go to your working directory and start a node js project.
```
npm innit -y
```

Then install dotenv to ensure that your API key does not get shared in the main build
```
npm i dotenv
```

Create a .env file where you will place your API key.

`API_KEY= YOUR_API_KEY`


