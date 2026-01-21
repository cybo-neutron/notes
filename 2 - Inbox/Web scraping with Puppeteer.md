---
noteID: 66882112-40a1-4763-99a1-3c98e0ac5caa
---

#backend #webscraping

Folder structure for large project
- `constants`**:** This includes all the constants we use in the project, like web page URLs, ID/class/XPath selectors.
- `exporters`**:** After we complete the web scraping, we need to export that data. This folder includes files proving that functionality, like exporting to CSV files, databases, etc. We can have separate files for each type.
- `interceptors`**:** This includes Any Puppeteer request interceptors.
- `navigators`**:** This includes different kinds of navigators for page navigation.
- `selectors`**:** This includes different kinds of selectors that we have to use to scrape data. We can have separate files per web page, grouping the selectors further.
- `tests`**:** If required, we can implement tests using a library like Jest to verify whether our implemented functionality is correct. Those tests can go under this folder.
- `utils`**:** When we do web scraping, we require utility functionalities like converting date formats, currency formatting, constructing page URLs, etc. These kinds of functionalities can go under `utils`.


### Navigating a webpage


configurations  while launching a website
- `executablePath`**:** If we want to use a different browser than the bundled one, specify the path here.
- `/usr/bin/google-chrome` **:** This is the location where Google Chrome is installed
- `timeout`**:** This is the maximum time that Puppeteer waits until the browser starts. If our computer is slow, then we might need to increase this.
- `headless`**:** When this is `true`, the browser will run in the background, and we won’t see the page load. We can set it to `false` if we need to see how it executes. This could be helpful in troubleshooting.
- `args`**:** These are additional command line arguments to pass to the browser instance.
- `--no-sandbox`**:** This disables sandbox mode in the browser.
- `--disable-setuid-sandbox`**:** This disables `setuid` sandbox that comes as a standalone executable and is located next to the Chromium that Puppeteer downloads.

```js
// launching a browser
const browser = await puppeteer.launch();
// OR
const browser = await puppeteer.launch({
    executablePath: '/usr/bin/google-chrome',
    args: ['--no-sandbox', '--disable-setuid-sandbox']
  });

// opening a new page
const page = await browser.newPage();

// navigating a webpage
await page.goto('https://www.educative.io/');
await page.goto("https://www.educative.io/", {    timeout: 40000,    waitUntil: "load",  });


// verify whether navigation is correct or not
console.log("Navigation successful : ", await page.url());
console.log("Title : ", await page.title());

// close browser
await browser.close()




```


### XPath

**XPath (XML Path Language)** is a query language for selecting elements from an XML/HTML document. It provides a way to navigate and locate elements in an XML structure using path expressions. XPath expressions are robust and have a lot of features that enable us to select any element in HTML.

```js

const element = (await  page.$x("//*[@id='product_description']/h2"))[0];
```

Evaluate Javascript
- allows to run js code within the context of a web page.
- provides a powerful way to interact with the page's DOM and extract information.
- 
Use cases of `evaluate` function
- Extracting text and data
- Transforming data
	- Convert date formats
	- Convert currencies
	- Round values
	- ... etc
	- 
- Access the browser's context
	- Data extraction
	- Access to browser API
	- Interaction with event handlers
```js
  const value = await element.evaluate((el) => el.textContent);
```

### Request Interception

- refers to capturing and manupulating requests made by a software application
- can occur at various levels
	- application layer
	- network layer
	- web browsers
- use cases of request interceptors
	- modifying headers and parameters
	- rate limiting and throttling
	- handling authentication
	- blocking unwanted requests
- 
```js
// enabling request interception
await page.setRequestInterception(true);

// 
page.on("request", (request) => {
  // modifying headers
  const headers = request.headers();
	console.log("headers before changing: ", headers)
	headers['accept-language'] = 'fr-CA'
	console.log("headers after changing: ", headers)

});


// blocking unwanted requests
page.on("request",(request)=>{
  const url = request.url();
  const blockedUrls = ["bootstrap.min.js"];
  for (const blockedUrl of blockedUrls) {
    if (url.includes(blockedUrl)) {
      request.abort();
    } else {
      request.continue();
    }
  }
})


// measuring rount trip time (RTT)
page.on('request', (request) => {
	request._requestStartTime = Date.now(); // Record the start time
	request.continue();
});

page.on('response', (response) => {
	const requestStartTime = response.request()._requestStartTime;
	const requestUrl = response.url();
	const responseTime = Date.now() - requestStartTime;
	console.log(`Request URL: ${requestUrl}`);
	console.log(`Response Time: ${responseTime} ms`);
});


// implementing rate-limit
 // Rate limit configurations
  const rateLimit = {
    maxRequests: 5,  // Maximum number of requests allowed in a given time period
    interval: 5000,  // Time interval in milliseconds (e.g., 1000 ms = 1 second)
    currentRequests: 0,
    lastRequestTime: 0,
  };

  // Listen on request event
  page.on('request', async (request) => {
    const currentTime = Date.now();
    const timeSinceLastRequest = currentTime - rateLimit.lastRequestTime;
    const url = request.url();

    // Check if the rate limit has been exceeded
    if (timeSinceLastRequest < rateLimit.interval && rateLimit.currentRequests >= rateLimit.maxRequests) {
      console.log('Rate limit exceeded.', rateLimit);
      console.log('Delayed request:', url);
      const delay = rateLimit.interval - timeSinceLastRequest;
      await new Promise((resolve) => setTimeout(resolve, delay));
    } else {
      console.log('Not delayed request:', url);
    }
    rateLimit.currentRequests++;
    rateLimit.lastRequestTime = currentTime;
    request.continue();
  });


```



### Debugging

- turn off headless mode : browser will open
- `slowMo` : execution will be in slow motion . unit in `ms`
```js
const browser = await puppeteer.launch({
    headless : false,
    slowMo:250
});
```


### `click` function
```js
const nextButtonSelector = "#default > div.container-fluid.page > div > div > div > section > div:nth-child(2) > div > ul > li.next > a";
page.click(nextButtonSelector)
```


