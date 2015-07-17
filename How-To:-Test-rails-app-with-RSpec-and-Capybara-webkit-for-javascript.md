
Basic details -    
1. [RSpec](https://www.relishapp.com/rspec) is a testing framework used to help us ensure that our software isn't buggy and prone to errors as we develop features for a given project.     
2. [Capybara](https://github.com/jnicklas/capybara) is an add-on to RSpec to help us write tests around a user's behavior. For example, we can write      
 "visit home_page_path" or "click_link 'About Us'" and the test knows what this means.    
3. [Capybara-webkit](https://github.com/thoughtbot/capybara-webkit) is a driver for capybara that understands javascript so that we can test the dynamic features of our pages.

Rails application doesn’t have enough JavaScript to warrant a full front-end test suite, but you can still automate a basic JavaScript test using RSpec and capybara-webkit.    
Here’s how to set up capybara-webkit with rspec and add a basic JavaScript spec.


##Steps to set up RSpec, Capybara, and Capybara-webkit in a new Rails app.

###Set up QT library
You will need to have the Qt libraries in order to install capybara-webkit for Ubuntu.
For other platforms please visit [capybara-webkit wiki](https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit)

	sudo apt-get install libqt4-dev


###To set up RSpec, capybara and capybara-webkit in a new Rails app
you’ll need to add this gem to your Gemfile and run bundle:

	group :development, :test do
		gem 'rspec-rails'
	end

	group :test do
		gem 'capybara'
  		gem 'capybara-webkit'
  		gem 'database_cleaner'
	end

Capybara-webkit runs your Rails app separately from your RSpec code, which means that the database transaction test strategy used by Rails leads to problems. The database_cleaner gem provides a nice workaround, which is why we need it in addition to the capybara gems.

Next, in config/application.rb, tell Rails to use RSpec format whenever it generates test code. This applies to things like    
 rails generate [controller|model|resource|scaffold].

	config.generators do |g|
		g.test_framework :rspec
		g.integration_tool :rspec
	end


Now run the RSpec installer to create the spec directory and the spec_helper.rb configuration file:

	rails generate rspec:install	

Now open spec_helper.rb and configure capybara, capybara-webkit, and database_cleaner as follows:

	require 'capybara/rspec'
	require 'capybara/webkit/matchers'
	Capybara.javascript_driver = :webkit

	RSpec.configure do |config|
	  	config.use_transactional_fixtures = false
		config.before(:each) do
    			DatabaseCleaner.start
  		end
  		config.after(:each) do
    			DatabaseCleaner.clean
  		end
 	 	config.include(Capybara::Webkit::RspecMatchers, :type => :feature)
	end

As we are using capybara-webkit we need to set transactional fixtures off because capybara-webkit use a separate server thread, which means the transaction is not visible to the client.
For true headless testing with JavaScript support, we can use the capybara-webkit driver (gem).

###Write a simple test

Browser-driven tests are known as feature specs (also referred as integration tests) in RSpec terminology, and belong in spec/features/. This is where we put our simple test.

Create a spec/features/home_spec.rb file put these lines in that:

	require 'spec_helper'

	feature 'Home' do
		it 'should not have JavaScript errors', :js => true do
			visit(root_path)
			expect(page).not_to have_errors
		end
	end

The most interesting part is :js => true. This RSpec metadata is what instructs capybara-webkit to run the test against a real HTTP version of your app, using the WebKit browser engine.     
Without :js => true, the normal capybara driver is used, which by default interacts with Rails directly via Rack.

###Running the test

If everything is fine, you should see this output when running the spec:

	$rspec ./spec/features/home_spec.rb
	.

	Finished in 0.00205 seconds
	1 example, 0 failures