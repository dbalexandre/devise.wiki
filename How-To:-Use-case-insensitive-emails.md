As [[https://github.com/plataformatec/devise/pull/670]] shows, you can make your devise users' emails case-insensitive by changing config/initializers/devise.rb to use

    ...
    config.case_insensitive_keys = [:email]
    ...

This works for forgot password, sign up, sign in, etc.