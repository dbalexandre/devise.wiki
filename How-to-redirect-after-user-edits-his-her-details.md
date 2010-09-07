Normally, after one edits the user form and submits. The page is redirected to the home route. To have Devise redirect to a custom route after edit, follow these steps:

1. Make sure you already have a copy of the registrations_controller.rb from Devise in your /app/controllers directory
2. Anywhere on the file. Include this method

```ruby
..def after_update_path_for(resource)
....edit_user_registration_path
..end
``` 

```ruby¬
  ··def foo¬
  ····puts 'bar'¬
  ··end¬
  ```

The above code, will redirect the user back to the edit page, after the form submits