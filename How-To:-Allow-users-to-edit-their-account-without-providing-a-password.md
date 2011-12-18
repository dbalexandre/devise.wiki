**Solution 1:**

1. Create a CRUD interface for your model and grant access to the edit page to each user. See https://gist.github.com/1056194 for an example.

**Solution 2:**

2a. Override the update_with_password in your model, replacing it with [update_without_password](https://github.com/plataformatec/devise/commit/c0017ce76d53fb67ec51f60c8b33b3ccaa30ffcf) and removing the unnecessary :current_password param ( which should be removed from your views as well )
NB: This method will restrict the user from being able to change their password from the registrations#edit view.

*for versions => 1.4.0 only*

```ruby
def update_with_password(params={})
  params.delete(:current_password)
  self.update_without_password(params)
end	
```

2b. Override the update_with_password in your model, removing the :password and :password_confirmation params and updating attributes directly - [Google Groups Discussion](http://groups.google.com/group/plataformatec-devise/browse_thread/thread/f4912157cdf107d9)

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

**Solution 3:**

1. Create a app/controllers/registrations_controller.rb that inherits from Devise::RegistrationsController.

2. Now let's write our own update action that does not ask for the current password:

```ruby
class RegistrationsController < Devise::RegistrationsController
  def update
    self.resource = resource_class.to_adapter.get!(send(:"current_#{resource_name}").to_key)

    # If the user has filled in any of the password fields, we'll update their password
    any_passwords = %w(password password_confirmation current_password).any? do |field|
      params[resource_name][field].present?
    end
    update_method = any_passwords ? :update_with_password : :update_without_password

    if resource.send(update_method, params[resource_name])
      set_flash_message :notice, :updated if is_navigational_format?
      sign_in resource_name, resource, :bypass => true
      respond_with resource, :location => after_update_path_for(resource)
    else
      clean_up_passwords(resource)
      respond_with_navigational(resource){ render_with_scope :edit }
    end
  end
end
```

3. In config/routes.rb add **:controllers => { :registrations => "registrations" }** to your **devise_for** root.

