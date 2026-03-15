[GitHub codespaces](https://github.com/features/codespaces) enable developers to create development environments in the cloud (AKA someone else's computers). The codespaces configuration in this repository uses the Docker Compose setup under the hood, so [that wiki page](https://github.com/otwcode/otwarchive/wiki/Docker) may also be helpful – in particular the sections starting with "Troubleshooting".

## Prerequisites
Cloud development environments have fewer prerequisites than local development. All you need to do is [fork the otwarchive repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)

## Getting Started

Go to your fork of the repository (something like https://github.com/brianjaustin/otwarchive but replace `brianjaustin` with your GitHub username). Click the "Code" button, then switch to the "Codespaces" tab. Here, you can see a list of codespaces you have for the repository. Since there won't be any yet, click the "+" button to create one.

By default, codespaces will launch a version of VS Code in your browser, but [that is configurable](https://docs.github.com/en/codespaces/setting-your-user-preferences/setting-your-default-editor-for-github-codespaces) if you wish to use another IDE like locally-installed VS Code or RubyMine. Once the page loads, it will run the Docker initialization script automatically to set up your environment. This will take several minutes the first time. (To speed up creating new codespaces, refer to the section below on prebuilds.) Once it is complete, the codespace will show a popup near the bottom right asking to open port 3000 in a browser. You can do that now, or go to the "Ports" tab to open it later.

Congratulations, you have your own copy of the Archive to play around with! :tada: You can change the files in the codespace, reload the Archive page, and watch as your change is reflected. (Note: some changes require the application to be restarted, which is documented [in the Docker wiki page](https://github.com/otwcode/otwarchive/wiki/Docker#updating-the-application).)

## Prebuilds

To speed up launching a new codespace, you can set up prebuilds to do the initial setup work behind the scenes. Refer to the [GitHub docs](https://docs.github.com/en/codespaces/prebuilding-your-codespaces/configuring-prebuilds) for more information. **Important:** this is configured on your fork, not on the main otwarchive repository.
