## redirect back to current page after signin?

First you need to store the current location, add this to your application controller:

	before_filter :store_location

	def store_location
		session[:user_return_to] = request.url unless params[:controller] == "devise/sessions"
		# If devise model is not User, then replace :user_return_to with :{your devise model}_return_to
	end

	def after_sign_in_path_for(resource)
		stored_location_for(resource) || root_path
	end


## redirect back to current page after oauth signin?

This is pretty straight forward. for an oauth signin, `request.env['omniauth.origin']` is automatically set. you can also fail back to whatever you'd like:

	class ApplicationController < ActionController::Base
		def after_sign_in_path_for(resource)
			return request.env['omniauth.origin'] || stored_location_for(resource) || root_path
		end
	end