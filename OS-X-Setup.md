**Note:** We strongly encourage use of our [[Vagrant package|Development Environment]] to set up your dev environment. Due to limited resources, we can't offer support for all local installs, so please proceed with the understanding that you'll have to do most of the troubleshooting on your own.

# Setup and installation

These instructions assume you are comfortable with your shell of choice. They also assume that you've installed [Xcode](https://developer.apple.com/xcode/) and therefore have the GNU toolchain. None of this needs to be run as root.

## 1. Install a package manager

These instructions will assume you have installed the package manager [Homebrew](http://brew.sh). To get Homebrew:

	/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## 2. Get Ruby

While macOS comes with Ruby pre-installed, you'll want to use the same version as us to avoid compatibility issues. 

There are two competing ways of managing Ruby environments on Unixes these days: [rbenv](https://github.com/rbenv/rbenv) and [RVM](http://rvm.io/). If you're already using one of these, you can set it to Ruby 2.3.4 and you're done. Otherwise, you'll need to install one and get yourself rubied up. 

These instructions will assume you're using rbenv. To install rbenv using Homebrew:

	brew install rbenv rbenv-gemset ruby-build

Follow the [setup instructions on the rbenv page](https://github.com/rbenv/rbenv#homebrew-on-macos) to get it into your shell environment. Then run rbenv to install Ruby 2.3.4:

	rbenv install 2.3.4
	rbenv global 2.3.4
	rbenv rehash
	ruby -v

If running `ruby -v` does not return the Ruby version you have set, you may still need to [add rbenv to bash](https://gorails.com/setup/osx/10.14-mojave#ruby).

## 3. Install, start, and configure prerequisites

	brew install git imagemagick redis mysql@5.7 elasticsearch
	brew tap homebrew/cask
	brew cask install phantomjs

If you don't have Java installed, you will need to install it for Elasticsearch. Homebrew will give you an error and some instructions:

	elasticsearch: Java 1.8 is required to install this formula.
	Install AdoptOpenJDK 8 with Homebrew Cask:
	  brew cask install homebrew/cask-versions/adoptopenjdk8
	Error: An unsatisfied requirement failed this build.

Follow the instructions and run `brew install elasticsearch` again.

Follow the brew startup instructions for Redis, Elasticsearch, and MySQL -- just copy and paste the commands:

	To have launchd start redis now and restart at login:
	  brew services start redis
	Or, if you don't want/need a background service you can just run:
	  redis-server /usr/local/etc/redis.conf


	We've installed your MySQL database without a root password. To secure it run:
	    mysql_secure_installation

	MySQL is configured to only allow connections from localhost by default

	To connect run:
	    mysql -uroot

	mysql@5.7 is keg-only, which means it was not symlinked into /usr/local,
	because this is an alternate version of another formula.

	If you need to have mysql@5.7 first in your PATH run:
	  echo 'export PATH="/usr/local/opt/mysql@5.7/bin:$PATH"' >> ~/.bash_profile

	For compilers to find mysql@5.7 you may need to set:
	  export LDFLAGS="-L/usr/local/opt/mysql@5.7/lib"
	  export CPPFLAGS="-I/usr/local/opt/mysql@5.7/include"

	For pkg-config to find mysql@5.7 you may need to set:
	  export PKG_CONFIG_PATH="/usr/local/opt/mysql@5.7/lib/pkgconfig"


	To have launchd start mysql@5.7 now and restart at login:
	  brew services start mysql@5.7
	Or, if you don't want/need a background service you can just run:
	  /usr/local/opt/mysql@5.7/bin/mysql.server start


	To have launchd start elasticsearch now and restart at login:
	  brew services start elasticsearch
	Or, if you don't want/need a background service you can just run:
	  elasticsearch

Because we're on an alternate version of MySQL, we'll need to force a symlink before we can follow the other setup instructions:

	brew link mysql@5.7 --force

Then run `mysql_secure_installation` and follow the instructions for setting up MySQL databases. MySQL is the most annoying of the packages you have to deal with here, but the brew instructions work. Make a note of the user name and password you've used to set up MySQL. You'll need it to configure your database.

## 4. Get the source code

Now you can simply clone the source:

	git clone https://github.com/otwcode/otwarchive.git

If you want to participate in the project and create pull requests the easy way, you should probably instead make yourself an account here on [GitHub](https://github.com/) if you don't already have one. [Fork the repo](https://github.com/otwcode/otwarchive/fork)! Get a copy of your repo locally using either the [excellent GitHub for Mac client](http://mac.github.com/) or the command line:

	git clone git@github.com:YOURGITHUB/otwarchive.git
	git remote add upstream git://github.com/otwcode/otwarchive.git

You add the original repository as a remote so you can track changes made to official repo.

## 5. Install the gems

`cd` to the project directory. You're now looking at a typical Rails app. It uses [Bundler](https://bundler.io) to manage dependencies, so you can install those easily:

	gem install bundler
	rbenv rehash
	bundle install

If you find that `bundle install` fails when installing the [Mysql2 gem](https://github.com/brianmario/mysql2), you may have installed a newer and incompatible version of MySQL, such as version 8.x. You can check your version with `mysql -V`. 

If your MySQL version is correct, you may have to [configure Bundler to use Homebrew's openssl directory when installing Mysql2](https://github.com/brianmario/mysql2/issues/1005#issuecomment-433219580).

## 6. Configure MySQL

	cp config/database.example config/database.yml

Edit the `database.yml` file and give it the MySQL username and password combo you used earlier. Test that your setup is working by running the rake tasks to build the db tables:

	bundle exec rake db:create:all
	bundle exec rake db:schema:load
	bundle exec rake db:migrate

**Note:** If you're getting an error on `schema:load`, you may need to either:
* Comment out `factory_girl` and `factory_girl_rails` in the Gemfile, bundle, and try running `bundle exec rake db:schema:load` again.
* Or, if getting `No such file or directory: redis.yml` Run **Step 7.** first, `cp config/redis.example config/redis.yml` then try running `bundle exec rake db:schema:load` again.


## 7. Configure Redis

	cp config/redis.example config/redis.yml
	
If you're not already using redis in other projects, change `dev.ao3.org` to `localhost` and move to the next step. If you are, read on.

Unfortunately, the Redis initialization forces you to set up Redis using a 'hostname:port' string instead of just taking a hash like you might expect. This doesn't let you specify which Redis database to use, which if you've already got data in a Redis instance is unacceptable. Let's fix that.

Edit `config/initializers/gem-plugin_config/redis.rb`. Replace these two lines:

	redis_host, redis_port = redis_config[rails_env].split(":")
	$redis = Redis.new(:host => redis_host, :port => redis_port)

With this one:

	$redis = Redis.new(redis_config[rails_env])

Put something like this into your `redis.yml`. Your db numbers might vary.

	test:
		:host: localhost
		:port: 6379
		:db: 17
	development:
		:host: localhost
		:port: 6379
		:db: 16
	production:
		:host: localhost
		:port: 6379
		:db: 16

## 8. Update your local config file

Edit `config/local.yml` and add anything to it that you want to change from `config/config.yml`. The file must be present even if empty.

## 9. Run the app:

	bundle exec rails server

If you're on Yosemite (OS X 10.10) or newer, you will need to use `bundle exec rails server -d`.

You might now need to fix a YAML engine problem. If Rails eventually exits with a yaml/psych parse error, edit `config/boot.rb` and add this line after Bundler.setup:

	YAML::ENGINE.yamler = 'syck'

Newer versions of Ruby are using a YAML engine that doesn't allow symbols in YAML files, and the OTW localization files are full of symbols. The syck engine is tolerant of symbols. Another way to solve this problem is to use rbenv to install an older Ruby. 1.9.0 and 1.9.1 should work, but will have bugs fixed in later versions of Ruby.
	
You can now visit [http://localhost:3000/](http://localhost:3000/) in your browser of choice and see an empty local archive.

## 10. Seed your database and load the site styles

	bundle exec rake db:otwseed
	bundle exec rake work:missing_stat_counters
	bundle exec rake skins:load_site_skins

You may also wish to [[create additional admin and user accounts|Development Data]].

## 11. Create Elasticsearch indexes

To create your search indexes (and fill them with data), run the tasks in [https://github.com/otwcode/otwarchive/blob/master/lib/tasks/search.rake search.rake]:

	bundle exec rake search:index_tags
	bundle exec rake search:index_works
	bundle exec rake search:index_pseuds
	bundle exec rake search:index_bookmarks

Note: If the above commands error with `Failed to open TCP connection to 127.0.0.1:9400` you might need to re-config to the port your elasticsearch is running on (i.e. Homebrew uses :9200 by default). Edit the port `ES_URL` in `config.yml`. 

## 12. Get a nicer URL

Now that you know you have a working install, you can install [Puma-dev](https://github.com/puma/puma-dev) and use prettier URLs like http://otwarchive.test/. Recommended for anybody working on more than one rack app project at a time.

## 13. Set up your test database

	bundle exec rake db:test:prepare

You'll need to edit `redis-cucumber.yml` to get Redis to work with cucumber tests. Remove the line that says

        dbfilename log/redis-cucumber-dump.rdb   

# Known Issues

## Install Nokogiri 1.6.8 - October 2016

If you’re using a MacBook and it won’t `bundle install` the `nokogiri` v.1.6.8 gem, you need to follow these instructions from http://john.hu/node/89:

Check your version of libxml2:

    brew list libxml2

If it is not installed and/or isn't libxml2 2.9.4, please use the following commands to upgrade it:

    brew update
    brew upgrade libxml2

After that, if you cannot install nokogiri 1.6.8 with the same error, you may also need to upgrade `code-selected`:

    xcode-select --install


Then run `bundle install` again.

## MySQL sql_mode=only_full_group_by error

If you receive an error like the following:

	Mysql2::Error: Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'otwarchive_development.subscriptions.id' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by: SELECT `subscriptions`.* FROM `subscriptions`  WHERE ((subscribable_id = 1677550 AND subscribable_type = 'Work') 
            OR (subscribable_id IN (202514) AND subscribable_type = 'User')
            OR (subscribable_id IN (NULL) AND subscribable_type = 'Series')) GROUP BY user_id

You made need to edit your MySQL config settings as described in Anuj Gakhar's ["MySQL Error caused by sql_mode=only_full_group_by" blog post](http://www.anujgakhar.com/2015/12/23/mysql-error-caused-by-sql_modeonly_full_group_by/).

__1.__ Copy the default config file:

	sudo cp $(brew --prefix mysql)/support-files/my-default.cnf /etc/my.cnf

If `my-default.cnf` is missing, try: 

	sudo cp /usr/local/etc/my.cnf /etc/my.cnf

__2.__ Edit the file to remove to remove `ONLY_FULL_GROUP_BY` and `STRICT_TRANS_TABLES` from `sql_mode` (you may only have one of these):

	sudo nano /etc/my.cnf

Example addition to `my.cnf`:
`sql_mode=STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION`

__3.__ After updating `my.cnf`, restart your mysql server.