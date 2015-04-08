Tested the below shown code with following environment:

```
Rails 4.2.0
ruby-2.2.1 [ x86_64 ]
devise      3.4.1
rspec-core  3.2.2
rspec-rails 3.2.1
```

**spec/rails_helper.rb**

```
RSpec.configure do |config|
  ....
  ....
  config.include Warden::Test::Helpers, type: :request
end
```

**spec/shared_contexts.rb**

```
RSpec.shared_context "api request global before and after hooks" do
  before(:each) do
    Warden.test_mode!
  end

  after(:each) do
    Warden.test_reset!
  end
end

RSpec.shared_context "api request authentication helper methods" do
  def sign_in(user)
    login_as(user, scope: :user)
  end

  def sign_out
    logout(:user)
  end
end
```

**/spec/requests/api/logout_spec.rb**

```
require 'rails_helper'
require 'shared_contexts'


RSpec.describe "Api Logout", :type => :request do
  include_context "api request authentication helper methods"
  include_context "api request global before and after hooks"

  let(:email) { 'test_user1@example.com' }
  let(:password) { 'password' }
  
  # Assumes you have FactoryGirl included in your application's test group.
  let!(:user) { create(:user, email: email, password: password) }

  context "DELETE /logout" do
    it "responds with 204 and signs out the signed-in user" do
      sign_in(user)

      # Till not figured out how to assert Warden has successfully logged in the user like we can do in a Devise controller spec by asserting subject.current_user. If anybody knows a way to do it please share.
      # expect(subject.current_user).to_not be_nil 

      delete "/logout"

      expect(response).to have_http_status(204)
    end
  end
end
```

**Note**: 

* I have still not figured out how to assert Warden has successfully logged in the user like we can do in a Devise controller spec by asserting `expect(subject.current_user).to_not be_nil`. If anybody knows a way to do it please share.

* The code above was implemented while working on a solution for the issue encountered and posted at http://stackoverflow.com/questions/29509584/devise-and-rspec-rails-how-to-sign-in-user-in-request-type-specs-specs-tagged/29510570#29510570

Thanks.