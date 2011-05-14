**Solution 1:**

Override update_with_password in your model
http://groups.google.com/group/plataformatec-devise/browse_thread/thread/f4912157cdf107d9

**Solution 2:**

1. Create a app/controllers/registrations_controller.rb that inherits from Devise::RegistrationsController.

2. Now let's write our own update action that does not ask for the current password:

```ruby
class RegistrationsController < Devise::RegistrationsController
  def update
    # Devise use update_with_password instead of update_attributes.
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

4a. Remove :current_password from your form. 

OR 

4b. Put the following logic in the update method of the controller if you have non-password attributes that changed but NOT the password; since for password change its always good to ask for the previous one.

```ruby
  params[resource_name].delete(:password) if params[resource_name][:password].blank?
  params[resource_name].delete(:password_confirmation) if params[resource_name][:password_confirmation].blank?
```