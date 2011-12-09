## Redirect back to current page after oauth signin?

this is pretty straight forward:

	class ApplicationController < ActionController::Base
		def after_sign_in_path_for(resource)
			return request.env['omniauth.origin'] || stored_location_for(resource) || root_path
		end
	end