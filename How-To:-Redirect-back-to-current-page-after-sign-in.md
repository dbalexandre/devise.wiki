## Code
In ApplicationController write following:

```
after_filter :store_location
def store_location
  session[:previous_urls] ||= []
  # store unique urls only
  session[:previous_urls].prepend request.fullpath if session[:previous_urls].first != request.fullpath
  # For Rails < 3.2
  # session[:previous_urls].unshift request.fullpath if session[:previous_urls].first != request.fullpath 
  session[:previous_urls].pop if session[:previous_urls].count > 2
end
def after_sign_in_path_for(resource)
  session[:previous_urls].last || root_path
end
```

## Explanation
Main idea is to use quese and keep two last visited urls and pick the last one.
When we are entered to article page, like "/articles/123", then clicked "sign in" and entered "/users/sign_in" page, urls stack will be following:

> ["/users/sign_in", "/articles/123"]

After signing in action, redirect to last url in queue "/articles/123".
Note, that when sign_in POST action occurs, it's url will not be stored, because it is the same, as the lastly saved, when we entered sign_in page. Also, we will not get queue, like…

> ["/users/sign_in", "/users/sign_in"]

…because we prepending only unique urls.