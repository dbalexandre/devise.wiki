WARNING: THIS REQUIRES DEVISE FROM GIT REPOSITORY BRANCH omniauth.

If you are looking for an overview of omniauth support, please check this page:

[http://github.com/plataformatec/devise/wiki/OmniAuth:-Overview](http://github.com/plataformatec/devise/wiki/OmniAuth:-Overview)

Devise provides a few helpers to aid testing. Since the <code>user_omniauth_authorize_path(:facebook)</code> link added to our views points to Facebook, we certainly don't want our integration tests to send users to Facebook. That said, Devise provides a way to short circuit these url helpers and make them point straight to the omniauth callback url, bypassing Facebook.

All you need to do is to call the following helpers:

    # Inside our (test|spec)_helper.rb
    Devise::OmniAuth.test_mode!

    # Inside our integration tests for OmniAuth
    setup { Devise::OmniAuth.short_circuit_authorizers! }
    teardown { Devise::OmniAuth.unshort_circuit_authorizers! }

However, since we are skipping the OmniAuth provider, we need to stub all following calls to the provider. Devise does not provide any facility to do these stubs, except if you are using an OAuth2 provider.

## OAuth2 stubs

If you are using an OAuth2 provider from OmniAuth (like Github, 37 Signals, Facebook, ...), Devise allows you to stub requests to the provider through a method called <code>Devise::OmniAuth.stub!</code>. This method yields a block and our integration tests at the end will look like this:

    # Inside our (test|spec)_helper.rb
    Devise::OmniAuth.test_mode!

    # Inside our integration tests for Oauth
    ACCESS_TOKEN = {
      :access_token => "plataformatec"
    }

    FACEBOOK_INFO = {
      :id => '12345',
      :link => 'http://facebook.com/user_example',
      :email => 'user@example.com',
      :first_name => 'User',
      :last_name => 'Example',
      :website => 'http://blog.plataformatec.com.br'
    }

    setup do
      Devise::OmniAuth.short_circuit_authorizers!
      Devise::OmniAuth.stub!(:facebook) do |b|
        b.post('/oauth/access_token') { [200, {}, ACCESS_TOKEN.to_json] }
        b.get('/me?access_token=plataformatec') { [200, {}, FACEBOOK_INFO.to_json] }
      end
    end

    teardown do
      Devise::OmniAuth.unshort_circuit_authorizers!
      Devise::OmniAuth.reset_stubs!
    end

    test "auth from Github" do
      assert_difference "User.count", 1 do
        visit "/users/sign_in"
        click_link "Sign in with Github"
      end

      assert_contain "Successfully authorized from Github account."
    end

Enjoy!