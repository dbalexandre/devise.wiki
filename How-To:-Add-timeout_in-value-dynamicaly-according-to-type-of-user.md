How I can add dynamic value in timeout_in. 
Example : devise :database_authenticatable, :registerable, :timeoutable , :omniauthable,:timeout_in =>  (current_user.email.nil? ? 2.weeks : 1.hour)

I want to set value of timeout_in according to user type.Any help?




