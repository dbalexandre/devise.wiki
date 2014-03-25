I have two scoped users: `users` and `students`.

I each have a different authentication key for logging in: `email` and `user_id`.

I want the different messages to popup when they try to login and fail.

  ```ruby
   devise:
    failure:
      user:
        invalid: 'Invalid email or password.'
      student:
        invalid: 'Invalid user ID or password.'
   ```