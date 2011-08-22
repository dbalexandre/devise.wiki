### How To: CanCan + Devise, The easy way.
**NOTICE: Only do this if you are NOT using a CRUD-based controller for managing your users.**

There are many ways to use CanCan with Devise, but most of them will require customizing Devise's registrations controller. Customizing that can bite you back sooner than later. 

With Devise properly installed just:

First, install CanCan and create your Ability class.

Second, create a sub-class of ApplicationController (controllers' folder):

```ruby
class AuthorizedController < ApplicationController
  before_filter :authenticate_user!
  check_authorization
  load_and_authorize_resource
end
```

Add this to your ApplicationController or AuthorizedController:

```ruby
   rescue_from CanCan::AccessDenied do |exception|
    flash[:error] = exception.message
    redirect_to root_url
  end
```

Now, every controller you need to be authorized must inherit Authorized controller.

```ruby
class BooksController < AuthorizedController
   # your actions
end
```

Done.

Consideration: If you are using a CRUD controller to manage your Users, there's no need to inherit AuthorizedController in UsersController. That will not work. You need to add the "before_filter :authenticate_user!" in UsersController and check permissions manually from within the actions.