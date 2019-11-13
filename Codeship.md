**Note: This page is a work in progress!**

We use [Codeship](https://codeship.com) to run our tests on code we've merged, and after the tests pass, it deploys the code to our staging environment so we can manually test it. We have it configured to retry feature groups three times if they fail.

# How to set up Codeship

1. In your browser, go to [Codeship](https://codeship.com).

2. Choose "Sign up with GitHub" to sign up with your GitHub account. (If you're not already signed in to GitHub, you'll be prompted to log in.)

3. GitHub will ask you to confirm that you want to authorize Codeship to access your account.

4. Follow [Codeship's instructions to create a new project](https://documentation.codeship.com/general/projects/getting-started/#create-a-project) using your fork of the otwarchive repository.

5. For the "Configure Project" step, make sure "Select your technology to prepopulate basic commands" is set to "I want to create my own custom commands." 

6. Under "Setup Commands," delete the suggested commands and enter the following:

```bash
rvm use $(cat .ruby-version) --install
gem install bundler
jdk_switcher home oraclejdk8
jdk_switcher use oraclejdk8
```

7. On the same page, delete any commands under "Configure Test Pipelines" and enter the following (you may need to choose "+ Add Pipeline" first if there's nowhere to enter text):

```bash
# The expectation is that this script is copied in to the test area
# on Codeship rather than run as a single script as having timings for
# each stage is useful.
export RAILS_ENV=test
bash ./script/codeship/test_prepare.sh
# bash ./script/codeship/try.sh rspec "bundle exec rspec spec"
bash ./script/codeship/try.sh rspec "bundle exec rspec spec/controllers"
bash ./script/codeship/try.sh rspec "bundle exec rspec spec/miscellaneous"
bash ./script/codeship/try.sh rspec "bundle exec rspec spec/models"
bin/rails db:environment:set RAILS_ENV=test
bundle exec rake db:drop
bash ./script/codeship/test_prepare.sh
# Adding "|| :" to the end of a command will force it to succeed,
# useful for ignoring failed tests
bash ./script/codeship/try.sh admins             "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh bookmarks          "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh collections        "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh comments_and_kudos "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh gift_exchanges     "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh importing          "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh other_a            "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh other_b            "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh prompt_memes_a     "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh prompt_memes_b     "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh prompt_memes_c     "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh search             "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh tag_sets           "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh tags_and_wrangling "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh users              "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
bash ./script/codeship/try.sh works              "bundle exec cucumber --tags ~@browserstack -f Ao3Cucumber::Formatter -r features features/\$TEST_RUN"
```

8. Choose "Save and go to dashboard" to save your configuration.

Next time you push to a branch on your repository, Codeship will run your tests!