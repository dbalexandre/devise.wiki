This works a lot like [[How To: Redirect to a specific page on successful sign in]], except you use the method:

```ruby
def after_sign_out_path_for(resource_or_scope)
  # logic here
end
```