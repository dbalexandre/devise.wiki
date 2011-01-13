Just populate a session named *resource_name*_return_to with your *complete* page path

Example:

def create
  session["#{resource_name}_return_to"] = complete_path
  super
end 