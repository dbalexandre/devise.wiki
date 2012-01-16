**Solution 1:**

1. Create a CRUD interface for your model and grant access to the edit page to each user. See https://gist.github.com/1056194 for an example.

**Solution 2:**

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

