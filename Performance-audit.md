## Intro

When looking at a website performance, one of the most important metrics is the website
load time. We measure this by the actual time it takes for the users to be able to
properly use the website.
In the tests performed on http://todolistme.net/ the full page load time is around 4.6 seconds
while the document complete event is triggered on average at 3.4 seconds.

According to Google's recommendations a website should aim for loading in under 4 seconds while
an ecommerce website should never take more than 2 seconds for loading.

_“2 seconds is the threshold for ecommerce website acceptability. At Google, we aim for under a half second.”_  - Maile Ohye, from Google

## Performance

Overall the website is properly optimized. The major optimization checklist being properly implemented.

### First Byte Time

The First Byte Time measures how long it takes for the server to start the actual output to the client browser.
This time is influenced by server-side processing ( database calls for example )
which needs to complete before the output starts.

The First Byte Time is **288ms** which is below the target of 400ms.

### Use persistent connections ( keep-alive )
Keep alive is a method to allow the same tcp connection for HTTP conversation instead of opening a new one with each new request.
This is enabled for all the resources loaded on the website which is great, allowing browsers to load more files efficiently
while greatly cutting down on the load time.

### Transfer Compression

Overall, the requests are properly using Gzip compression which ensures a smaller
data transfer. The only file not using Gzip compression is the website's favicon which could potentially be 7kb smaller.


### Image compression

All the images loaded by the website are properly compressed and optimized, there's no other improvement that can be made.


## Optimization

### Caching static content

Analyzing the http://todolistme.net/ the most obvious issue is that static content is not cached.
This means images and other such elements will be loaded each time instead of getting cached in the browser.

A list of files for which Browser Cache should be leveraged:

FAILED - (No max-age or expires) - http://todolistme.net/images/tick.png

FAILED - (No max-age or expires) - http://todolistme.net/images/sort_order.png

FAILED - (No max-age or expires) - http://todolistme.net/images/delete.gif

FAILED - (No max-age or expires) - http://todolistme.net/images/copy.png

FAILED - (No max-age or expires) - http://todolistme.net/images/top_saved.png

FAILED - (No max-age or expires) - http://todolistme.net/images/category_down.png

FAILED - (No max-age or expires) - http://todolistme.net/images/category_up.png

FAILED - (No max-age or expires) - http://todolistme.net/images/arrow_up.png

FAILED - (No max-age or expires) - http://todolistme.net/images/top_sync_waiting.png

FAILED - (No max-age or expires) - http://todolistme.net/images/top_sync_error.png

FAILED - (No max-age or expires) - http://todolistme.net/images/top_sync_on.png

FAILED - (No max-age or expires) - http://todolistme.net/images/undo.png

FAILED - (No max-age or expires) - http://todolistme.net/images/arrow_down.png

FAILED - (No max-age or expires) - http://todolistme.net/css/style_g.css

FAILED - (No max-age or expires) - http://todolistme.net/images/purge.png

FAILED - (No max-age or expires) - http://todolistme.net/images/print.png

FAILED - (No max-age or expires) - http://todolistme.net/images/top_sync.png

FAILED - (No max-age or expires) - http://todolistme.net/images/top_not_saved.png

FAILED - (No max-age or expires) - http://todolistme.net/javascript/lists.js

FAILED - (No max-age or expires) - http://todolistme.net/javascript/lib.js

FAILED - (No max-age or expires) - http://todolistme.net/javascript/javascript_e.js

FAILED - (No max-age or expires) - http://todolistme.net/images/top_new_window.png

FAILED - (No max-age or expires) - http://todolistme.net/images/adddivider.png

FAILED - (No max-age or expires) - http://todolistme.net/images/texture.png

FAILED - (No max-age or expires) - http://todolistme.net/images/addlist.png

FAILED - (No max-age or expires) - http://todolistme.net/images/info.png

FAILED - (No max-age or expires) - http://todolistme.net/favicon.ico

Adding proper browser caching support for these files will result in far less requests
being made when loading the website a second time, improving user experience.

### Other optimizations:

Looking at the list of network requests we can see that the longest time when loading
the page is used for the:
1. The Twitter widget: 613ms
2. The Google Ads implementation: 490ms

These 2 requests each take longer than the actual website's First Byte Time which is always under 400ms.


## Looking at our Todo App

The page load time of our Todo app is consistently under 800ms which makes it in the top 1% in terms of load time.
This is achieved with using asynchronous requests and no images.
It's also worth mentioning that having no Advertisements or social widgets present also
helps keeping the load times low.

### Looking forward
In order to maintain such performance as the app scales, having asynchronous data
loading ( when connected to an actual server ) will ensure that the app is properly
loaded and available to the user without getting blocked by a database request.

The app is currently using local storage for storing the Todo data which can be
linked to more persistent storage options in way which will make users feel the
requests are instant.

If advertisements will be needed in the future ( or social widgets ), we should ensure
that they are loaded after the initial page load so the actual user interaction is not blocked due to 
those external loading times.

