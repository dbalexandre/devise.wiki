Set your locale & Make your default_url_options a class method in your ApplicationController

```ruby
    def set_locale
      I18n.locale = params[:locale]
    end

    def self.default_url_options(options={})
      options.merge({ :locale => I18n.locale })
    end
```
