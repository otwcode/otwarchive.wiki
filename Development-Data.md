If you're using Docker or a local development environment, you will be starting off with minimal development data. Here are some tips for creating data on your development environment.

# Creating users

To create and activate a user account, first launch the [Rails console](http://guides.rubyonrails.org/command_line.html#rails-console):

    bundle exec rails c

If you are using Docker try 

    docker compose exec web rails c

Then you can create and activate a user account by entering the following, replacing the values as desired:

    User.new(login: "desired_username", email: "user@example.com", password: "desired_password", password_confirmation: "desired_password", age_over_13: "1", terms_of_service: "1").activate

If you'd like to make it possible to create user accounts through your local archive website, enter the following commands:

    setting = AdminSetting.first
    setting.account_creation_enabled = true
    setting.last_updated_by = 1
    setting.save

A "Create an Account!" link should now appear on your local site's homepage, or you can visit the new user path directly: /signup.

# Creating admins

Creating and logging into an admin account will allow you to perform tasks such as managing user permissions (e.g. make a user a tag wrangler) and modifying your archive's settings through the admin interface. 

To create an admin account, run the following script from your command line (not the Rails console) and enter information as prompted:

    bundle exec rails runner script/create_admin.rb

If you are using Docker you can try

    docker compose exec web rails runner script/create_admin.rb

The script triggers an email with a temporary password. If you can access the email in your development logs, you can follow the instructions there. If not, you'll need to set a password from the Rails console:

    bundle exec rails c
    admin = Admin.find_by(login: "admin-name")
    admin.update(password: "desired_password")
    admin.roles = ["superadmin"]
    admin.save

Please note that the "Log In" option at the top of every page will not allow you to log in to an admin account. Instead, go to the admin login path and use the form there: /admin/login.

An admin account with the "superadmin" role has access to all admin functions.

# More information

The [Archive of Our Own FAQs](http://archiveofourown.org/faq) may be helpful when creating other types of data through your dev environment's interface.