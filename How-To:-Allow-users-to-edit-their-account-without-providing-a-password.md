By default, Devise allows users to change their password using the registerable module. But sometimes, developers want to create other actions that allow the user to change their information without requiring a password. In such cases, the best option is for you to manually create a controller:
```ruby
    class SettingsController < ApplicationController
      def edit
        @user = current_user
      end

      def update
        @user = User.find(current_user.id)
        if @user.update_attributes(params[:user])
          # Sign in the user bypassing validation in case his password changed
          sign_in @user, :bypass => true
          redirect_to root_path
        else
          render "edit"
        end
      end
    end
```
In the example above, the user will be able to change any information they want. Including the password, e-mail etc. If you want users to update all information except the password itself, you can use `update_without_password` provided by Devise and then proceed to implement the views. For example:
```ruby
    class SettingsController < ApplicationController
      def update
        @user = User.find(current_user.id)
        email_changed = @user.email != params[:user][:email]
        password_changed = !params[:user][:password].empty?
        successfully_updated = if email_changed or password_changed
          @user.update_with_password(params[:user])
        else
          @user.update_without_password(params[:user])
        end

        if successfully_updated
          # Sign in the user bypassing validation in case his password changed
          sign_in @user, :bypass => true
          redirect_to root_path
        else
          render "edit"
        end
      end

    end
```
The above example takes care of validating the presence of users' current password if changing email or password. Otherwise it lets the request process without requiring current password. Remember, Devise models are like any model in your application. If you want to provide custom behavior, just implement new actions and new controllers. Don't try to bend Devise.

### Using with Apotomo

Add the following line in your [Apotomo](https://github.com/apotonick/apotomo) widget class:

    include Devise::Controllers::Helpers