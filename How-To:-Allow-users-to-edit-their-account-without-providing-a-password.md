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

1. Copy the registrations_controller.rb file from Devise (remember to copy the controller from the same devise version as your devise gem)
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

Here is another strategy: 

By default, Devise will validate a :password or a :password_confirmation field if those fields are passed in as part of the params hash. The way to prevent it from returning a "password cannot be blank" error is to remove those fields from the hash if there is nothing in them. Something like this would do the trick:

```ruby
  params[:user].delete(:password) if params[:user][:password].blank?
  params[:user].delete(:password_confirmation) if params[:user][:password].blank? and params[:user][:password_confirmation].blank?
  @user.update_attributes(params) 
```

You can also use the update_with_password Devise method to accomplish the same thing.

And one more strategy:

You can override the update_with_password in your model.

```ruby
def update_with_password(params={}) 
  if params[:password].blank? 
    params.delete(:password) 
    params.delete(:password_confirmation) if params[:password_confirmation].blank? 
  end 
  update_attributes(params) 
end 
```

And be sure to **delete** from your edit view the **:current_password** field.