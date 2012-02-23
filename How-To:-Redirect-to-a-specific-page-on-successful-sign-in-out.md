_config/routes.rb_

```ruby
devise_for :user do
  root :to => "welcome#index"
end
```

If you already have a `root` path, be sure to place it before devise's root path for users; otherwise, even unauthenticated users will redirect to your user root_path.

This does not work with Rails 3.0.7 in production mode. Use this instead:

```ruby
match '/user' => "welcome#index", :as => :user_root
```

If you are using  a gem that reads to URI for certain processing (like simple-navigation) the new URI will be '/users' even though you are at the '/welcome' URI (highlight is lost in simple-navigation and submenus are not rendered).

So the solution can be achieved with this:

_app/controllers/application_controller.rb_

```ruby
def after_sign_in_path_for(resource)
  stored_location_for(resource) || welcome_path
end
```

To make the above work, the root path has to be publicly visible!

The resulting URI will be  '/welcome', which can be properly processed.

### After signing out

This works a lot like the above, except you use the method:

```ruby
def after_sign_out_path_for(resource_or_scope)
  # logic here
end
```