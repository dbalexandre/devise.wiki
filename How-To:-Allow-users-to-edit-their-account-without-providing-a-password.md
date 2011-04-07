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

4. Remove :current_password from your form

5. In app/models/user.rb, add the following method:

```ruby
def password_required?
  new_record?
 end
```
