delegate "after_registration(or signup)" is nothing.
so i had some tries.
this way is simple. (more than other way.)

## 1. make a new controller "RegistrationsController.rb"
```ruby
class RegistrationsController < Devise::RegistrationsController
  def create
    build_resource

    if resource.save
      # set_flash_message :notice, :signed_up
      render :text => "i just want landing page. :("
      # sign_in_and_redirect(resource_name, resource)
    else
      clean_up_passwords(resource)
      render_with_scope :new
    end
  end
end
```
## 2. Modify Routes
Routes.rb
```ruby
devise_for :users
devise_scope :user do
get 'signup' => 'registrations#new', :as => :new_user_registration
post 'signup' => 'registrations#create', :as => :user_registration
end
```

controller name is must ***registrations***
***

Just create a session with name *resource_name*_return_to  and populate it with your desired complete page path

Example:

def create <br />
  &nbsp;&nbsp;session["#{resource_name}_return_to"] = complete_path <br/>
  &nbsp;&nbsp;super <br />
end 