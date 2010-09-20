If you're not using the registerable module with Devise views you may also want to not force the user to fill password and password_confirmation when editing an existing user account. 

To do that just add the following method and it will be automatically used in Devise:

```ruby
 class User < ActiveRecord::Base

   devise :database_authenticatable, :recoverable, :validatable

 protected
   def password_required?
    !persisted? || password.present? || password_confirmation.present?
  end
end
```

And if you are still using Rails 2.x, which doesn't have 'persisted?' the method should look like this:
```ruby
 protected
   def password_required?
    new_record? || destroyed? || password.present? || password_confirmation.present?
  end
end
```

Here is an alternate strategy: 

1. Copy the registrations_controller.rb file from Devise
2. Place this into your /app/controllers directory.
3. In config/routes.rb add **:controllers => { :registrations => "registrations" }** to your **devise_for** root.
4. Make sure you name the file registrations_controller.rb
5. Change the first line: **class Devise::RegistrationsController < ApplicationController** to **class RegistrationsController < ApplicationController**
6. Scroll to the **def_update** method and replace **if resource.update_with_password(params[resource_name])** with **if resource.update_attributes(params[resource_name])**
7. In /models/user.rb, add the following method:

```ruby
def password_required?
  new_record?
 end
```