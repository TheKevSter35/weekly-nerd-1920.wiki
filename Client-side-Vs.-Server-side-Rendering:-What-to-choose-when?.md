# Client-side Vs. Server-side Rendering: What to choose when?

During the course PWA and RTW I'm learning Client-side and Server-side Rendering. But what is the different and what are the benefits?

## Server-side rendering

Server-side rendering is a way to render web pages on the browsers. This way of rendering dynamic web content follows:

1. The user sends a request to a website.
1. The server checks the resource, complies and prepares the HTML content.
1. This compiled HTML is sent to the client's browser for further rendering.
1. The browser downloads the HTML and makes it visible to the user.
1. After that the browser downloads the JS and makes the page interactive.

![1_MQzcTaB8X3PvfO0esEmrOQ](https://user-images.githubusercontent.com/43183768/86009215-3b001a80-ba1a-11ea-8be6-f03e8362ab6b.png)

In this process, all the burden of getting the dynamic content, converting it to HTML, and sending it to the browser remains on the serve. This increase the page load time compared to the page load time for a static site where there is no dynamic content to render.

## Client-side rendering

Client-side rendering display the websites in a different way. It will be executed trough do client browser. This approach is powered with JavaScript frameworks and libraries like ReactJS or Node.js.

1. The user sends a request to a website.
1. Instead of a Server, a CDN (Content Delivery Network) can be used to serve static HTML, CSS and supporting files to the user
1. The browser downloads the HTML and then the JS, meanwhile the user sees a loading symbol.
1. After the browser fetches the JS, it makes API requests to fetch the dynamic content and processes it to render the final content
1. After the server responds, the final content is rendered using DOM processing on the client browser

![1_jtN-us9XXvKkSJImzhzMiA](https://user-images.githubusercontent.com/43183768/86015405-cfba4680-ba21-11ea-831e-819f0ebb0aec.png)

## Client-side rendering (CSR) vs. Server-side rendering (SSR) - Comparison

Since both the approaches are different in the way the content is processed, each method has its benefits

### Web page load time
The web page load time is the time taken between when a request is sent to the server and when is it rendered on the browser. This is important if the load time is long then the user will leave the page.

### Impact of Caching
Caching has become the need for the day now. To speed up heavy web applications, every browser, as well as the web server, employs caching mechanisms to cache the reusable scripts on the client's machine. (for PWA: Service worker) This improves the load time overall. Client-side rendering can work with no internet connection (except if you're using a API). In Server-side rendering the request to the server is always sent. The page load time is then higher in comparison with Client-side rendering

### Impact on SEO
For a business website, optimizing it for search engines is essential. For example a metadata. With Client-side rendering the page is dynamic rendered with JS. his means the change of metadata from one page to another relies on JavaScript execution. You need an extra step to create metadata for each page.

With Server-side rendering the complete page is compiled with the right metadata and sent to the front-end only after getting the final HTML content. This ensures the page metadata is always accurate irrespective of whether the crawler allows the use of JavaScript or not. This makes SSR a better solution to search-engine-optimized pages.
