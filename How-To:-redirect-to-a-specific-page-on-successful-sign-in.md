## redirect back to current page after signin?

See [[How to: redirect to a specific page on successful sign in and sign out]].

## redirect back to current page after oauth signin?

This is pretty straight forward. for an oauth signin, `request.env['omniauth.origin']` is automatically set. you can also fail back to whatever you'd like:

	class ApplicationController < ActionController::Base
	  def after_sign_in_path_for(resource)
	    request.env['omniauth.origin'] || stored_location_for(resource) || root_path
	  end
	end

## redirect back to current page **without** oauth signin?

    class ApplicationController < ActionController::Base                                                                                                          
      protect_from_forgery   
                                                                                                                                     
      def after_sign_in_path_for(resource)                                                                                                                      
        sign_in_url = url_for(:action => 'new', :controller => 'sessions', :only_path => false, :protocol => 'http')                                            
        if request.referer == sign_in_url                                                                                                                    
          super                                                                                                                                                 
        else                                                                                                                                                    
          stored_location_for(resource) || request.referer || root_path                                                                                         
        end                                                                                                                                                     
      end                                                                                                                                                       
    end

If you don't put stored_location_for before request.referer you'll get some weird behaviour and sometimes, you won't get to the stored location.