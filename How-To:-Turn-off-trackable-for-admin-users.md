Turn off trackable for admin users:

```ruby
class User < ActiveRecord::Base
  def update_tracked_fields!(request)
    super(request) unless admin?
  end
end
```
