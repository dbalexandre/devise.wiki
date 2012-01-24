By default, Devise allows users to change their password using the registerable module. But sometimes, developers wants to create other actions that allows the user to change their information without requiring a password. In such cases, the best option is for you to manually create a controller:

    class SettingsController < ApplicationController
      def edit
        @user = current_user
      end

      def update
        @user = User.find(current_user.id)
        if @user.update_attributes(params[:user])
          # Sign in the user by passing validation in case his password changed
          sign_in @user, :bypass => true
          redirect_to root_path
        else
          render "edit"
        end
      end
    end

In the example above, the user will be able to change any information he wants. Including the password, e-mail etc. If, you want users to update all information except the password itself, you can use `update_without_password` provided by Devise and then proceed to implement the views. Remember, Devise models are like any model in your application. If you want to provide custom behavior, just implement new actions and new controllers. Don't try to bend Devise.