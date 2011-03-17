1.Make your app rendering for iOS devices
In the app/controllers/application_controller.rb add this code
`
before_filter :adjust_format_for_iphone
  private
    def adjust_format_for_iphone    
          request.format = :ios if ios_user_agent?
    end
    
    def ios_user_agent?
        request.env["HTTP_USER_AGENT"]
        request.env["HTTP_USER_AGENT"][/(Mobile\/.+Safari)/]
    end `

2.Set devise to display views for iOS
In the config/initializers/devise.rb, look for the 'config.navigational_formats' and add every other formats your have
`config.navigational_formats = [:"*/*", "*/*", :html, :ios]`

3.Create every view you need for devise (login form, signup form, ...)
Name your view like 'new.**ios**.erb' 
eg: 'app/views/devise/sessions/new.ios.erb' for login form

4.Create an initializer in the folder config/initializers
Add this code into your initializer

`ActionController::Responder.class_eval do
  alias :to_ipad :to_html
end`

