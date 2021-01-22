# Client-side Vs. Server-side Rendering: What to choose when?

During the courses PWA and RTW. I'm learning Client-side and Server-side Rendering. But what is the different and what are the benefits?

## Server-side rendering

Server-side rendering is a way to render dynamic web content on the browsers.

1. The user sends a request to the site.
1. The server checks the resource, complies and prepares the HTML content.
1. This compiled HTML is sent to the client's browser for further rendering.
1. The browser downloads the HTML and makes it visible to the user.
1. The browser then downloads the JS and makes the page interactive.

![1_MQzcTaB8X3PvfO0esEmrOQ](https://user-images.githubusercontent.com/43183768/86009215-3b001a80-ba1a-11ea-8be6-f03e8362ab6b.png)

In this process, all the burden of getting the dynamic content, converting it to HTML, and sending it to the browser remains on the server. This increase the page load time compared for the page load time off a static site where there is no dynamic content to render.

## Client-side rendering

Client-side rendering display the websites in a different way. It will be executed trough do client browser. This approach is powered with JavaScript frameworks and libraries like ReactJS or Node.js.

1. The user sends a request to a website (usually via a browser).
1. Instead of a Server, a CDN (Content Delivery Network) can be used to serve static HTML, CSS and supporting files to the user
1. The browser downloads the HTML and then the JS, during the loading state.
1. After the browser fetches the JS, it makes API requests to fetch the dynamic content and processes it to render the final content
1. After the server responds, the final content is rendered using DOM processing on the client browser

![1_jtN-us9XXvKkSJImzhzMiA](https://user-images.githubusercontent.com/43183768/86015405-cfba4680-ba21-11ea-831e-819f0ebb0aec.png)

## Client-side rendering (CSR) vs. Server-side rendering (SSR) - Comparison

Since both the approaches are different in the way the content is processed, each method has its benefits

### Web page load time
The web page load time is the time taken between when a request is sent to the server and when is it rendered on the browser. This is important if the load time is long then the user will leave the page.

### Impact of Caching
Caching has become the need for the day now (During PWA for example). To speed up heavy web applications, every browser, as well as the web server, employs caching mechanisms to cache the reusable scripts on the client's machine. (for PWA: Service worker) This improves the load time overall. Client-side rendering can work with no internet connection (except if you're using a API). In Server-side rendering the request to the server is always sent. The page load time is then higher in comparison with Client-side rendering

### Impact on SEO
For a business website, optimizing it for search engines is essential. Search engines read and understand your websites using automated bots. 
For example a metadata. With Client-side rendering the page is dynamic rendered with JS. This means the change of metadata from one page to another relies on JavaScript execution. You need an extra step to create metadata for each page.

With Server-side rendering the complete page is compiled with the right metadata and sent to the front-end only after getting the final HTML content. This ensures the page metadata is always accurate irrespective of whether the crawler allows the use of JavaScript or not. This makes SSR a better solution to search-engine-optimized pages.


## Pros and cons

### Server-side rendering

Pros
* Beter SEO
* Good for static websites
* the First page load faster

Cons
* A lot requests are send
* Less interactions  
* long loading times for pages.


### Client-side rendering

Pros
* Pages load faster after the first load
* JS libraries (for example ReactJS or Node.js)

Cons
* First page load can be slow.
* Use of external libary's 


## Example RTW.

Building My gaming quiz. I was looking for what the server should render and what the client should render. For Example The server will send a message to the players that the game is starting and loads an IMG which the users have to guess. If the client guess the correct game then he gets a different message then all other players. He sees (Fallout is correct) while the other clients sees (player 1 won this round). The second message is server side render because everyone will get it.

![](https://user-images.githubusercontent.com/43183768/81080010-90bfb700-8ef0-11ea-8d9d-7f906e3e16d6.png)

[RTW](https://github.com/TheKevSter35/real-time-web-1920)


## Example PWA
For PWA. I used dynamic content (gifs) to load on the page. So the user can search all sort kind of gifs. The gifs were Server-side rendered because of the use of a API. Only The downside for this is that the page load slower if you're searching for high quality gifs. But in combination with server worker or a local storage the second load will be faster because the user already visited ones. I also enhancements the performance with lighthouse (Google Audit) to load the site faster.

[Click here to see how i did that](https://github.com/TheKevSter35/progressive-web-apps-1920)

## So what to choose?

What you gonna choose depends on which one is the right one for your project. 

For example if your website involves repeated dynamic content rendering Then SSR is the better choice. A Server machine has high compute power and fast networking speed. It can process a  number of requests for processing. As result fetching content on the server front becomes faster  then a Client machine. Client machine have limited compute power. it will take some time for fetching and rendering the dynamic content on the client-side. This means that the time to render content will be longer, 

If you are creating a web application then CSR is the better choice. A web application involves a lot user interactions since the users performs data entry and generate reports for example application that can be used for Project management were the first load can be slow but after that the clicks don't take long compared with SSR were a lot of request are send that increase the loading time.

For a website, a customer is okay if the new web page loads on every click since the caching would typically take care of speeding up the rendering.  SSR also ensures the right metadata for crawlers - this makes SSR better for websites then CSR. 

Like a already said it depends what is right for your project. But consider every mention factors. The wrong choice might cost redevelopment of your project and that result to extra working time what nobody wants. The right choice might reduce your code management efforts in the future. So choosing the right one can be a important step during your a project.

Source: https://dev.to/solutelabs/client-side-vs-server-side-rendering-what-to-choose-when-20od
