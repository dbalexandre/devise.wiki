_config/routes.rb_

    namespace :user do
        root :to => "welcome#index"
    end


If you are using  a gem that reads to uri for certain processing (like simple-navigation) the new uri will be '/users' even though you are at the '/welcome' uri (highlight is lost in simple-navigation and submenus are not rendered).

So the solution can be achieved with this 

_app/controllers/application_controller.rb_

	def after_sign_in_path_for(resource)
  		stored_location_for(resource) || welcome_path
	end

To make the above work, the root path has to be publicity visible!

the resulting uri wil be  '/welcome', which can be properly processed 
