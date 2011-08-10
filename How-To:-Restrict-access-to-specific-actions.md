In each controller you can either require blanket authorization (in order to access any action within the controller, the user must be authenticated) using 

```ruby
class UsersController < ApplicationController
  before_filter :authenticate_user!
  ...
end
```

You can SELECTIVELY restrict access to certain actions using :only, and :except. The two example below have the same effect.

```ruby
class UsersController < ApplicationController
   before_filter :authenticate_user!, :only => [:edit, :update, :destroy]
   ...
end
```

or
 
```ruby
class UsersController < ApplicationController
   before_filter :authenticate_user!, :except => [:index, :show, :new, :create]
   ...
end
```

or use router extension

```ruby
App::Application.routes.draw do
  devise_for :users, :admins
  authenticate do
    resource :profile
  end
  authenticate :admin do
    resources :users
  end
end
```