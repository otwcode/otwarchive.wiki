**Note: This page is a work in progress!**

We use [Coveralls](https://coveralls.io/) to tell us how much of our code (and which lines!) is covered by our [Cucumber and Rspec tests](https://github.com/otwcode/otwarchive/wiki/Automated-Testing). It updates whenever we merge new code and our tests finish running on [Codeship](https://codeship.com). (We've set it up with Codeship rather than Travis-CI because it requires that tests be run either sequentially or in parallel with a shared filesystem.)

It's a good idea to run Coveralls on your own copy of the otwarchive repository to make sure your changes have test coverage before you submit a pull request. You can set it up using the following instructions.


# Set up Coveralls locally

To enable local reports, edit `~/bin/run_cucumber` in your Vagrant environment to include `TEST_LOCAL=yes` (any value can be used). This will be rolled in to the next version of Vagrant.


# Set up Coveralls with Codeship

These instructions assume you have already [signed up for Coveralls](https://coveralls.io/sign-up) using your GitHub account and [added your otwarchive repository](https://coveralls.io/repos/new).

1. In your browser, go to [Codeship](https://codeship.com).

2. Choose "Sign up with GitHub" to either sign up or log in with your GitHub account. (You'll need to be logged in to your GitHub account, and if it's your first time using Codeship, you will have to authorize Codeship.)

3. If this is your first time using Codeship, you'll be on the create project screen. If not, under "Select Project..." choose "Create a new project."

4. Follow [Codeship's instructions to create a new project](https://documentation.codeship.com/general/projects/getting-started/#create-a-project). Use your fork of the otwarchive repository.

5. In the "Project Settings" menu, choose "Test Settings."

6. On the "Configure Your Tests" page, enter the following under "Setup Commands": 
    ```
RUBY_DEV=$(cat .ruby_version)
rvm install $RUBY_DEV
rvm use $RUBY_DEV
gem install bundler
    ```

7. On the same page, enter the following under "Configure Test Pipelines" (you may need to choose "+ Add Pipeline" first if there's nowhere to enter text): 
    ```
export RAILS_ENV=test
bash ./script/prepare_codeship.sh
bash ./script/try_command.sh rspec "bundle exec rspec spec "
bundle exec rake db:drop
bash ./script/prepare_codeship.sh
# This rune forces something to succeed. "|| :"
bash ./script/try_command.sh admins             "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh bookmarks          "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh collections        "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh comments_and_kudos "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh gift_exchanges     "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh importing          "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh other_a            "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh other_b            "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh prompt_memes_a     "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh prompt_memes_b     "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh prompt_memes_c     "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh tags_and_wrangling "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh users              "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bash ./script/try_command.sh works              "bundle exec cucumber -f progress -r features features/\$TEST_RUN"
bundle exec rake coveralls:push
    ```

8. Choose "Save Changes" to save your configuration.

9. Go to the "Configure Your Environment" page by choosing "Environment Variables" from the "Project Settings" menu.

10. In the "Key" field, enter `COVERALLS_REPO_TOKEN`. 

11. Enter your Coveralls repo token in the "Value" field. (You can find your token near the top of your repository's Coveralls page, in a small text field labeled "Token.")

12. Choose "Save Configuration."

Next time you push to a branch on your repository, Codeship will run your tests!