# Setting up alerts when using Blueprint

If you are using the [Blueprint](http://www.blueprintcss.org) CSS framework or any other CSS framework that defines **alert** and **notice** classes you might find a problem adding the following lines to your _app/views/layouts/applications.html.erb_:

```html
<p class="notice"><%= notice %></p>
<p class="alert"><%= alert %></p>
```

When you install Devise with `rails generate devise:install` it tells you to add those lines but in the case of [Blueprint](http://www.blueprintcss.org), the way it defines **alert** and **notice** classes makes them always visible so that won't work because what we want is to keep them hidden until there's something to show, the solution is to iterate the `flash` hash this way:

```ruby
<% flash.each do |key, message| %>
    <%= content_tag(:div, message, :class => "flash #{key}") %>
<% end %>
```

This will generate the following elements:

```html
<div class='flash notice'> This is a notice </div>
<div class='flash alert'> This is an alert </div>
```
If you want user the Devise flash message without change the code html/rails code, you 
can use the mixing features of Sass/Blueprint overwriting the css class
```sass
.alert {
	 @extend .error;
	 boder-left: none;
	 border-left-width : 0px;
	 border-right-width : 0px;

      }
.notice {
	  @extend .success;
	  @extend .no_side_border; 
	  border-right-color : red;
	  border-left-width: 0px;
	  border-right-width: 0px;
	}
```
		
