We have two options to allow users to edit their password:

* Use the **registerable** module, which will give you both sign up and edit user features;
* Handle your own passwords controller to allow users editing their password. Example:

```ruby
class PasswordsController < ApplicationController
  before_filter :authenticate_user!

  def edit
    @user = current_user
  end

  def update
    @user = current_user

    if @user.update_with_password(params[:user])
      sign_in(@user, :bypass => true)
      redirect_to root_path, :notice => "Password updated!"
    else
      render :edit
    end
  end
end
```

If you don't want to use _update_with_password_, which will require to enter the current password, see [[How To: Allow users to edit their account without providing a password]].