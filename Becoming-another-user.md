This is a useful administration feature I've seen on a few apps where you can quickly "become" one of the users to see what their profile and screens look like.

The implementation is simple but it took me a while to find out how to do it, so I'm recording it here:

    class AdminController < ApplicationController
      before_filter authenticate_user!
  
      def become
        return unless current_user.is_an_admin?
        sign_in(:user, User.find(params[:id]))
        redirect_to root_path
      end
    end