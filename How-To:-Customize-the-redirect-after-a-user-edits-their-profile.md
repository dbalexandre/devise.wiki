Normally, after a user edits their profile they are redirected to the root_path. To have Devise redirect to a custom route after an update, follow these steps:

1. Make sure you already have a copy of the registrations_controller.rb from Devise in your /app/controllers directory (check Configuring Controller in Devise README for more information).
2. In this controller file, add this protected/private method:

```ruby
def after_update_path_for(resource)
  edit_user_registration_path # You can put whatever path you want here
end
```

The above code, will redirect the user back to the edit page, after the form submits with success.


**Alternatively**, you can define user_root in your config/routes.rb:-

```ruby
devise_for :users do
 get 'users', :to => 'users#show', :as => :user_root # Rails 3
end
```

Where 'users#show' is the controller/action you want to redirect to.

**...or** (though not quite as elegant) you can just add a new match clause to your config/routes.rb:

```ruby
match 'user_root' => 'users#show'
```
