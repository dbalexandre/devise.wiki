-h2. Option 1 - Creating an admin model

2 	  	

-

3 	  	

-First generate the model and migration for the Admin role:

4 	  	

-

5 	  	

-```sh

6 	  	

-$ rails generate devise Admin

7 	  	

-```

8 	  	

-

9 	  	

-Configure your Admin model

10 	  	

-

11 	  	

-```ruby

12 	  	

-class Admin < ActiveRecord::Base

13 	  	

- devise :database_authenticatable, :trackable, :timeoutable, :lockable

14 	  	

- attr_accessible :email, :password, :password_confirmation

15 	  	

-end

16 	  	

-```

17 	  	

-

18 	  	

-Adjust the generated migration:

19 	  	

-```ruby

20 	  	

-class DeviseCreateAdmins < ActiveRecord::Migration

21 	  	

- def self.up

22 	  	

- create_table(:admins) do |t|

23 	  	

- t.database_authenticatable :null => false

24 	  	

- t.trackable

25 	  	

- t.lockable

26 	  	

- t.timestamps

27 	  	

- end

28 	  	

- end

29 	  	

-

30 	  	

- def self.down

31 	  	

- drop_table :admins

32 	  	

- end

33 	  	

-end

34 	  	

-```

35 	  	

-

36 	  	

-Routes should be automatically updated to contain the following

37 	  	

-```ruby

38 	  	

- devise_for :admins

39 	  	

- devise_for :users

40 	  	

-```

41 	  	

-

42 	  	

-Enjoy!

43 	  	

-

44 	  	

-h2. Option 2 - Adding an admin attribute

45 	  	

-

46 	  	

-The easiest way of supporting an admin role is to simply add an attribute that can be used to identify administrators.

47 	  	

-

48 	  	

-```sh

49 	  	

-$ rails generate migration add_admin_to_user admin:boolean

50 	  	

-```

51 	  	

-

52 	  	

-Add this to the migration:

53 	  	

-

54 	  	

-```ruby

55 	  	

-class AddAdminRole < ActiveRecord::Migration

56 	  	

- def self.up

57 	  	

- add_column :users, :admin, :boolean, :default => false

58 	  	

- end

59 	  	

-

60 	  	

- def self.down

61 	  	

- remove_column :users, :admin

62 	  	

- end

63 	  	

-end

64 	  	

-```

65 	  	

-

66 	  	

-Next, execute the migration script:

67 	  	

-

68 	  	

-```sh

69 	  	

-$ rake db:migrate

70 	  	

-```

71 	  	

-

72 	  	

-Now you're able to do identify administrators:

73 	  	

-

74 	  	

-```ruby

75 	  	

-if current_user.admin?

76 	  	

- # do something

77 	  	

-end

78 	  	

-```

79 	  	

-

80 	  	

-If the page could potentially not have a `current_user` set then:

81 	  	

-

82 	  	

-```ruby

83 	  	

-if current_user.try(:admin?)

84 	  	

- # do something

85 	  	

-end

86 	  	

-```

87 	  	

-

88 	  	

-With the above way if `current_user` were `nil`, then it would still work without raising an `undefined method 'admin' for nil:nilClass` exception.

89 	  	

-

90 	  	

-The code below can be used to grant admin status to the current user.

91 	  	

-

92 	  	

-```ruby

93 	  	

-current_user.update_attribute :admin, true

94 	  	

-```