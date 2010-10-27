Sometimes you want to add custom validation to the user before logging them in. In this case I needed to implement a account_active boolean (true or false) check. So if it's true it will allow the user to login and create a session, if false it will display the "account not active" error.

**Overwrite the active? method in your model (User) and add your validation logic.
**
You want to return super && (true or flase)

```ruby
      def active?
        # Comment out the below debug statement to view the properties of the returned self model values.
        # logger.debug self.to_yaml
        account_active = self.account_active 
        	
        super && account_active?
      end
```

In this case it checks the boolean value to account_active and it return it's value to the sign in method that called it.

The original active? method can be found in *devise / lib / devise / models / authenticatable.rb  *
