Just create a session with name *resource_name*_return_to  and populate it with your desired complete page path

Example:

def create <br />
  &nbsp;&nbsp;session["#{resource_name}_return_to"] = complete_path <br/>
  &nbsp;&nbsp;super <br />
end 