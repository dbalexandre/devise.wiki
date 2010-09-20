Whenever user lands on edit_user_registration_path, and tries to save the form. One may receive the following error: **"Current password can't be blank"**. This happens when the user submits the form, but does not input a current password.

To disable current password:

1. Copy the registrations_controller.rb file from Devise
2. Place this into your /app/controllers directory.
3. In config/routes.rb add **:controllers => { :registrations => "registrations" }** to your **devise_for** root.
4. Make sure you name the file registrations_controller.rb
5. Change the first line: **class Devise::RegistrationsController < ApplicationController** to **class RegistrationsController < ApplicationController**
6. Scroll to the **def_update** method and replace **if resource.update_with_password(params[resource_name])** with **if resource.update_attributes(params[resource_name])**
7. In /models/user.rb, add the following method:

`def password_required?
  new_record?
 end`

Thats it! 


