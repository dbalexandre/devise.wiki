For obvious security reason, a user CANNOT modify his password when signed in .... to change his password, a user must use the same  password_token process as in the 'forgotten password'

**Suggested implementation :**

link to be used   :   change_password_path(current_user)
with a warning message :
" For security reason, if you want to reset your password, you will be signed out and you will receive an email with instructions about how to reset your password in a few minutes."

In the routes.rb  ( the **change_password** action will be written in the registrations controller)
 
    devise_for :users, :controllers => { .... :passwords => "users/passwords", :registrations => "users/registrations", ..}
    devise_scope :user do
     match "/change_password" => "users/registrations#change_password", :method => :get
    ..
    end

customized registrations controller   ( change_password cannot be written in the password controller...)

    class Users::RegistrationsController < Devise::RegistrationsController
       # GET /change_password
       def change_password
          signed_in = signed_in?(resource_name)
          scope = Devise::Mapping.find_scope!(resource_name)
          Devise.sign_out_all_scopes ? sign_out : sign_out(scope)
          set_flash_message :notice, :signed_out if signed_in
          redirect_to new_user_password_path
      end

add a notice in the devise locales
locales/devise/devise.en.yml
  devise:
    registrations:
        signed_out: 'You have been Signed out. Instructions about how to reset your password will be sent to you by email'

customized passwords controller
    class Users::PasswordsController < Devise::PasswordsController
    end

customized passwords views
    views/users/passwords/new.html.haml
    views/users/passwords/edit.html.haml

