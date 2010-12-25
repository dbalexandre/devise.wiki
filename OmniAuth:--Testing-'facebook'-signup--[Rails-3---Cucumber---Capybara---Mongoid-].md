environment Rails 3 / Devise 1.2 / mongoid 2.0.0.beta 20 / cucumber 0.9.4 / capybara 0.4.0)

features/env.rb  ( added

    Devise::OmniAuth.test_mode!

    After do
     Devise::OmniAuth.unshort_circuit_authorizers!
     Devise::OmniAuth.reset_stubs!(:facebook)
    end

features/facebook_connect.feature
    Feature: Facebook connect
      In order to log into the system
      As a user
      I want to register a new account with the system using my facebook identity

    @wip	
    Scenario: Sign in with Facebook
      When I go to the login page
      And I follow "Sign in with Facebook"
      And Facebook reply
      Then I should see "Successfully authorized from Facebook account"

devise.steps
    ACCESS_TOKEN = {
      :access_token => "plataformatec"
    }

    FACEBOOK_INFO = {
      :id => '12345',
      :link => 'http://facebook.com/user_example',
      :email => 'johndoe@example.com',
      :first_name => 'John',
      :last_name => 'Doe',
      :website => 'http://blog.plataformatec.com.br'
    }

    When /^Facebook reply$/ do 
      Devise::OmniAuth.short_circuit_authorizers!
      Devise::OmniAuth.stub!(:facebook) do |b|
        b.post('/oauth/access_token') { [200, {}, ACCESS_TOKEN.to_json] }
        b.get('/me?access_token=plataformatec') { [200, {}, FACEBOOK_INFO.to_json] }
      end

      visit '/users/auth/facebook/callback'
    end

run :  rake cucumber:wip

    --profile wip
    Using the wip profile...
    Feature: Facebook connect
      In order to log into the system
      As a user
      I want to register a new account with the system using my facebook identity

      @wip
      Scenario: Sign in with Facebook                                     # features/devise/5-facebook_connect.feature:8
        When I go to the login page                                       # features/step_definitions/web_steps.rb:23
        And I follow "Sign in with Facebook"                              # features/step_definitions/web_steps.rb:33
        And Facebook reply                                                # features/step_definitions/devise_steps.rb:78
        Then I should see "Successfully authorized from Facebook account" # features/step_definitions/web_steps.rb:113

    1 scenario (1 passed)
    4 steps (4 passed)
    0m1.224s
