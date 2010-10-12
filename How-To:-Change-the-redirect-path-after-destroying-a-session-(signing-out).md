In your application controller file **/controllers/application_controller.rb** include the following private method (below private):

```ruby
class ApplicationController < ActionController::Base
  private

  # Overwriting the sign_out redirect path method
  def after_sign_out_path_for(resource_or_scope)
        root_path
  end
end
```

You want to **change** the **root_path** in the method **after_sign_out_path_for** to change where devise redirects the users after signing out. The method is overwriting the one contained in **'/devise/controllers/helpers.rb' **within the gem.