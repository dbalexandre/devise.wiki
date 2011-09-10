**Solution 1:**

1a. Remove :current_password from your form. 

OR 

1b. Put the following logic in the update method of the controller if you have non-password attributes that changed but NOT the password; since for password change its always* good to ask for the previous one (*unless you are using omniauth and the previous password is blank).

```ruby
  params[resource_name].delete(:password) if params[resource_name][:password].blank?
  params[resource_name].delete(:password_confirmation) if params[resource_name][:password_confirmation].blank?
```

**Solution 2:**

1. Create a CRUD interface for your model and grant access to the edit page to each user. See https://gist.github.com/1056194 for an example.

**Solution 3:**

3a. Override the update_with_password in your model, replacing it with [update_without_password](https://github.com/plataformatec/devise/commit/c0017ce76d53fb67ec51f60c8b33b3ccaa30ffcf) and removing the unnecessary :current_password param ( which should be removed from your views as well )

*for versions => 1.4.0 only*

```ruby
def update_with_password(params={})
  params.delete(:current_password)
  self.update_without_password(params)
end	
```

3b. Override the update_with_password in your model, removing the :password and :password_confirmation params and updating attributes directly - [Google Groups Discussion](http://groups.google.com/group/plataformatec-devise/browse_thread/thread/f4912157cdf107d9)

*for versions =< 1.3.4 only*

```ruby
def update_with_password(params={}) 
  if params[:password].blank? 
    params.delete(:password) 
    params.delete(:password_confirmation) if 
    params[:password_confirmation].blank? 
  end 
  update_attributes(params) 
end 
```

**Solution 4:**

1. Create a app/controllers/registrations_controller.rb that inherits from Devise::RegistrationsController.

2. Now let's write our own update action that does not ask for the current password:

```ruby
class RegistrationsController < Devise::RegistrationsController
  def update
    # Override Devise to use update_attributes instead of update_with_password.
    # This is the only change we make.
    if resource.update_attributes(params[resource_name])
      set_flash_message :notice, :updated
      # Line below required if using Devise >= 1.2.0
      sign_in resource_name, resource, :bypass => true
      redirect_to after_update_path_for(resource)
    else
      clean_up_passwords(resource)
      render_with_scope :edit
    end
  end
end
```

3. In config/routes.rb add **:controllers => { :registrations => "registrations" }** to your **devise_for** root.

