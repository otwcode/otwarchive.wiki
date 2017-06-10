**Note: This page is a work in progress!**

We use [Coveralls](https://coveralls.io/) to tell us how much of our code (and which lines!) is covered by our [Cucumber and Rspec tests](https://github.com/otwcode/otwarchive/wiki/Automated-Testing). It updates whenever we merge new code and our tests finish running on [Codeship](https://codeship.com). (We've set it up with Codeship rather than Travis-CI because it requires that tests be run either sequentially or in parallel with a shared filesystem.)

It's a good idea to run Coveralls on your own copy of the otwarchive repository to make sure your changes have test coverage before you submit a pull request. You can set it up using the following instructions.


# Set up Coveralls locally

To enable local reports, edit `~/bin/run_cucumber` in your Vagrant environment to include `TEST_LOCAL=yes` (any value can be used). This will be rolled in to the next version of Vagrant.


# Set up Coveralls with Codeship

These instructions assume you have already [signed up for Coveralls](https://coveralls.io/sign-up) using your GitHub account and [added your otwarchive repository](https://coveralls.io/repos/new), and also that you have [set up Codeship](https://github.com/otwcode/otwarchive/wiki/Codeship#how-to-set-up-codeship).

1. In your browser, go to [Codeship](https://codeship.com).

2. Choose "Login" to log in with your GitHub account.

3. Under "Select Project..." choose the project for your fork of the otwarchive repository.

4. In the "Project Settings" menu, choose "Test Settings."

5. On the "Configure Your Tests" page, under "Configure Test Pipelines," add the following at the bottom of your configuration: 
    ```sh
    bundle exec rake coveralls:push
    ```

6. Choose "Save Changes" to save your configuration.

7. Go to the "Configure Your Environment" page by choosing "Environment Variables" from the "Project Settings" menu.

8. In the "Key" field, enter `COVERALLS_REPO_TOKEN`. 

9. Enter your Coveralls repo token in the "Value" field. (You can find your token near the top of your repository's Coveralls page, in a small text field labeled "Token.")

12. Choose "Save Configuration."

Next time you push to a branch on your repository, Codeship will send your information to Coveralls!