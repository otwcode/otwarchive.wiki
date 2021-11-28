**Note: This guide is deprecated. The files necessary for this setup are removed in [AO3-6260](https://otwarchive.atlassian.net/browse/AO3-6260).**

We use [Codeship](https://codeship.com) to run our tests on code we've merged, and after the tests pass, it deploys the code to our staging environment so we can manually test it. We have it configured to retry feature groups three times if they fail.

# Skip tests

If we know for sure a pull request's changes are not covered by our tests, and we just want to deploy them quickly to staging, we can add `[skip codeship tests]` to the merged commit message to do just that ([#3690](https://github.com/otwcode/otwarchive/pull/3690)).

# Set up

1. In your browser, go to [Codeship](https://codeship.com).

2. Choose "Sign up with GitHub" to sign up with your GitHub account. (If you're not already signed in to GitHub, you'll be prompted to log in.)

3. GitHub will ask you to confirm that you want to authorize Codeship to access your account.

4. Follow [Codeship's instructions to create a new project](https://documentation.codeship.com/general/projects/getting-started/#create-a-project) using your fork of the otwarchive repository.

5. For the "Configure Project" step, make sure "Select your technology to prepopulate basic commands" is set to "I want to create my own custom commands." 

6. Under "Setup Commands," delete the suggested commands and enter the following:

```bash
rvm use $(cat .ruby-version) --install
./script/codeship/setup.sh
```

7. On the same page, delete any commands under "Configure Test Pipelines" and enter the following (you may need to choose "+ Add Pipeline" first if there's nowhere to enter text):

```bash
# The expectation is that this script is copied in to the test area
# on Codeship rather than run as a single script as having timings for
# each stage is useful.
#
# Adding "|| :" to the end of a command will force it to succeed,
# useful for ignoring failed tests
export RAILS_ENV=test
export CUCUMBER_FORMAT=Ao3Cucumber::Formatter
export CUCUMBER_RETRY=1
./script/codeship/test_prepare.sh
./script/codeship/try.sh rspec "bundle exec rspec spec/controllers"
./script/codeship/try.sh rspec "bundle exec rspec spec/models"
./script/codeship/try.sh rspec "bundle exec rspec --exclude-pattern 'spec/{controllers,models}/**/*.rb'"
./script/codeship/test_prepare.sh
./script/codeship/try.sh admins             "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh bookmarks          "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh collections        "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh comments_and_kudos "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh gift_exchanges     "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh importing          "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh other_a            "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh other_b            "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh prompt_memes_a     "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh prompt_memes_b     "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh prompt_memes_c     "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh search             "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh tag_sets           "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh tags_and_wrangling "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh users              "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
./script/codeship/try.sh works              "bundle exec cucumber --tags ~@browserstack features/\$TEST_RUN"
```

8. Choose "Save and go to dashboard" to save your configuration.

Next time you push to a branch on your repository, Codeship will run your tests!