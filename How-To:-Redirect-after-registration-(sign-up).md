The proposed way is available since Devise 1.2.rc.

## 1. Make a new controller "RegistrationsController" and customize the appropriate method:

```ruby
class RegistrationsController < Devise::RegistrationsController
  protected

  def after_sign_up_path_for(resource)
    redirect_to some_special_page
  end
end
```

You can see the whole lists of methods to customize on Devise source:

https://github.com/plataformatec/devise/blob/master/app/controllers/devise/registrations_controller.rb

## 2. Modify config/routes.rb to use the new controller

```ruby
devise_for :users, :controllers => { :registrations => "registrations" }
```
