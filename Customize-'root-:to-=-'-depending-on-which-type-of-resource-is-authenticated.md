If you are using more than one Devise model in your application, you can customize the root '/' route for each user type individually.


When a Devise User model resource visits '/' (s)he will be  presented the index action of user_controller.rb

     root :to => 'user#index', :constraints => lambda {|r|
         r.env['warden'].user.class.name == 'User'
     }

When a Devise Admin model resource visits '/' (s)he will be  presented the index action of admin_controller.rb

     root :to => 'admin#index', :constraints => lambda {|r|
         r.env['warden'].user.class.name == 'Admin'
     }

