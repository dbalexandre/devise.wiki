In some applications, it's useful to have a guest `User` object to pass around even before the (human) user has registered or logged in.  Normally, you want this guest user to persist as long as the browser session persists.

Our approach is to create a guest user object in the database and store its id in `session[:guest_user_id]`.  When (and if) the user registers or logs in, we delete the guest user and clear the session variable.  A helper function, `current_or_guest_user`, returns `guest_user` if the user is not logged in and `current_user` if the user is logged in.

    # file: app/helpers/application_helper.rb
    module ApplicationHelper
      ...
      # if user is logged in, return current_user, else return guest_user
      def current_or_guest_user
        if current_user
          if session[:guest_user_id]
            logging_in
            guest_user.destroy
            session[:guest_user_id] = nil
          end
          current_user
        else
          guest_user
        end
      end
      
      # find guest_user object associated with the current session, 
      # creating one as needed
      def guest_user
        guest_user_id = session[:guest_user_id] ||= User.create(:name => "guest").id
        User.find(guest_user_id)
      end

      # called (once) when the user logs in, insert any code your application needs
      # to hand off from guest_user to current_user.
      def logging_in
      end      
      ...
    end
