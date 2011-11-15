Since version 1.2, Devise supports integration with [OmniAuth](http://github.com/intridea/omniauth). This wiki page will cover the basics to have this integration working using an OAuth provider as example.

**Facebook example**

The first step then is to add OmniAuth OAuth to our application, this can be done in our Gemfile:

``` ruby
gem "oa-oauth", :require => "omniauth/oauth"
```
With Rails 3.0.3, use this in your Gemfile instead if rails is having trouble loading oauth core:

``` ruby    
gem "omniauth"
```

As of 1.0.0, Omniauth doesn't contain providers strategies anymore. So you should add the strategies as gems on your Gemfile. 

``` ruby
gem "omniauth-facebook"
gem "omniauth-twitter"
```

Generally, the gem name is "omniauth-#{provider}" where provider can be `"Facebook"`, `"Twitter"` or any other provider. For a full list, please check [Omniauth wiki](https://github.com/intridea/omniauth/wiki/List-of-Strategies). 

Next, you need to declare the provider in your config/initializers/devise.rb:

``` ruby
config.omniauth :facebook, "APP_ID", "APP_SECRET"
```

If you run into an OpenSSL error like this: 

``` ruby
OpenSSL::SSL::SSLError (SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed):
```

Then you need to explicitly tell omniauth where to locate your ca_certificates file.  This can be done with the following (depending on the OS you are running on):

``` ruby
config.omniauth :facebook, "APP_ID", "APP_SECRET",
      {:client_options => {:ssl => {:ca_path => '/etc/ssl/certs'}}} 
```

If your app is running on Heroku (and you have been pulling your hair out for hours), the config section needs to look like this:

``` ruby
config.omniauth :facebook, "APP_ID", "APP_SECRET",
      {:scope => 'email, offline_access', :client_options => {:ssl => {:ca_file => '/usr/lib/ssl/certs/ca-certificates.crt'}}} 
```

A deeper discussion of this error can be found here: https://github.com/intridea/omniauth/issues/260

And make your model (e.g. app/models/user.rb) omniauthable:

``` ruby
devise :omniauthable
```

Add next method to model:

``` ruby
def self.find_for_facebook_oauth(access_token, signed_in_resource=nil)
  data = access_token['extra']['raw_info']
  if user = User.find_by_email(data["email"])
    user
  else # Create a user with a stub password. 
    User.create!(:email => data["email"], :encrypted_password => Devise.friendly_token[0,20]) 
  end
end
```
_note:_ This is simply an example. your application must take precautions if using User.find_by_email to link an existing User with a facebook account.
 
Notice that Devise 1.2 only allows you to make one model omniauthable. If we have chosen a model named User and "devise_for :users" is already added to your config/routes.rb, Devise will create the following url methods:

* user_omniauth_authorize_path(provider)
* user_omniauth_callback_path(provider)

Note that devise does not create *_url method. While you will never use the second method directly, you only need to add the first one to your layouts in order to provide facebook authorization:

``` ruby
<%= link_to "Sign in with Facebook", user_omniauth_authorize_path(:facebook) %>
```

By clicking on this link, the user will be redirected to facebook. (If this link doesn't exist, try restarting the server.) After inserting his credentials, we will be redirected back to your application. However this will fail as we have not implemented the callback yet. To implement a callback, the first step is to go back to our config/routes.rb file and tell Devise in which controller we will implement Omniauth callbacks:

``` ruby
devise_for :users, :controllers => { :omniauth_callbacks => "users/omniauth_callbacks" }
```

Now we just add the file "app/controllers/users/omniauth_callbacks_controller.rb":

``` ruby
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
end
```

The callback should be implemented as an action with the same name as the provider. Here is an example action for our facebook provider that we could add to our controller:

``` ruby
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
  def facebook
    # You need to implement the method below in your model
    @user = User.find_for_facebook_oauth(request.env["omniauth.auth"], current_user)

    if @user.persisted?
      flash[:notice] = I18n.t "devise.omniauth_callbacks.success", :kind => "Facebook"
      sign_in_and_redirect @user, :event => :authentication
    else
      session["devise.facebook_data"] = request.env["omniauth.auth"]
      redirect_to new_user_registration_url
    end
  end
end
```

This action has a few aspects worth describing:

1. All information retrieved from Facebook by OmniAuth is available as a hash at request.env["omniauth.auth"]. Check omniauth docs for more information.

2. In case a valid user is given from our model, we should sign it in. Notice we set a flash message using one of Devise's default messages, but that is up to you. Next, we sign the user in and redirect it. We pass the :event => :authentication to the sign_in_and_redirect method to force all authentication callbacks to be called.

3. In case the user is not persisted, we store the OmniAuth data in the session. Notice we store this data using "devise." as key namespace. This is useful because Devise removes all the data starting with "devise." from the session whenever a user signs in, so we get automatic session clean up. At the end, we redirect the user back to our registration form.

As of March, Omniauth now calls through to the app for dynamic configuration settings and you will need to define a route for `/auth/:provider` that results in a 404 so Omniauth knows how to proceed. The reasoning behind this can be found here: http://stackoverflow.com/questions/5531263/omniauth-doesnt-work-with-route-globbing-in-rails3 Inside your devise_scope :user routes block, add this:
  
``` ruby
get '/users/auth/:provider' => 'users/omniauth_callbacks#passthru'
```

And then add this method inside of the previously created Omniauth Callbacks Controller:

``` ruby
def passthru
  render :file => "#{Rails.root}/public/404.html", :status => 404, :layout => false
end
```

NOTE: This only does something if the user went through the oauth flow, and you build a User resource instead of creating one then redirect them to the signup page to gather further info from the user

Notice that Devise RegistrationsController by default calls "User.new_with_session" before building a resource. This means that, if we need to copy data from session whenever a user is initialized before sign up, we just need to implement new_with_session in our model. Here is an example that copies the facebook email if available:

``` ruby
class User < ActiveRecord::Base
  def self.new_with_session(params, session)
    super.tap do |user|
      if data = session["devise.facebook_data"] && session["devise.facebook_data"]["extra"]["user_hash"]
        user.email = data["email"]
      end
    end
  end
end
```

Finally, if you want to allow your users to cancel sign up with Facebook, you can redirect them to "cancel_user_registration_path". This will remove all session data starting with "devise." and the new_with_session hook above will no longer be called.

**Using OmniAuth with redirect after sign in**

If the user accesses a restricted page, you'll probably want to authenticate them and then redirect back to the original requested page. In a normal devise installation you would store the redirect url in a session variable. As of 10/12/2011, the session variable was dropped for the facebook and google_apps OmniAuth Strategies. Here is a work around until that is fixed. Add this to your application_controller.rb

``` ruby
def authenticate_user!
  if !current_user
    # This should work, but session is lost. See https://github.com/plataformatec/devise/issues/1357
    # session[:return_to] = request.fullpath
    redirect_to user_omniauth_authorize_path(:google_apps, :origin => request.fullpath)
  end
end   

def after_sign_in_path_for(resource)
  # This should work, but session is lost. See https://github.com/plataformatec/devise/issues/1357
  # return_to = session[:return_to]
  # session[:return_to] = nil
  return_to = request.env['omniauth.origin']
  stored_location_for(resource) || return_to || root_path  
end   
```

**Using OmniAuth without other authentications**

If you are using ONLY omniauth authentication, you need your own sessions controller and define at least a named route called new_user_session. Below is an example of such routes (you don't need to include it if you are also using database or other authentication with omniauth):

``` ruby
devise_for :users, :controllers => { :omniauth_callbacks => "users/omniauth_callbacks" } do
  get 'sign_in', :to => 'users/sessions#new', :as => :new_user_session
  get 'sign_out', :to => 'users/sessions#destroy', :as => :destroy_user_session
end
```

**OpenID and Google Apps examples**

Add OmniAuth OpenID to your Gemfile:

``` ruby
gem 'omniauth-openid'
```

In order to use following features, you have to require openid store in Devise initializer. For example:

``` ruby
require 'openid/store/filesystem'
```

* OpenID

Add following code to Devise initializer

``` ruby
config.omniauth :open_id, :store => OpenID::Store::Filesystem.new('/tmp'), :require => 'omniauth-openid'
config.omniauth :open_id, :store => OpenID::Store::Filesystem.new('/tmp'), :name => 'google', :identifier => 'https://www.google.com/accounts/o8/id', :require => 'omniauth-openid'
```

and use this to your view

``` ruby
link_to "sign in with yahoo", user_omniauth_authorize_path(:open_id, :openid_url => "http://yahoo.com")
link_to "sign in with google", user_omniauth_authorize_path(:google)
```

* Google Apps

Devise initializer:

``` ruby
config.omniauth :google_apps, OpenID::Store::Filesystem.new('/tmp'), :domain => 'gmail.com'
```

User Model:

``` ruby
def self.find_for_googleapps_oauth(access_token, signed_in_resource=nil)
  data = access_token['user_info']
  if user = User.find_by_email(data['email'])
    user
  else #create a user with stub pwd
    User.create!(:email => data['email'], :password => Devise.friendly_token[0,20])
  end
end

def self.new_with_session(params, session)
  super.tap do |user|
    if data = session['devise.googleapps_data'] && session['devise.googleapps_data']['user_info']
      user.email = data['email']
    end
  end
end

```

View:

``` ruby
link_to 'GMail', user_omniauth_authorize_path(:google_apps)
```
And that is all you need! After you get your integration working, it's time to write some tests:

[https://github.com/intridea/omniauth/wiki/Integration-Testing](https://github.com/intridea/omniauth/wiki/Integration-Testing)
