This repo contains the openSUSE defaults and branding modifications
of the Xfce desktop.

If you want to work on modifications for a new release, please create a
branch based on the latest version, make your changes there and push
it as new branch to GitHub.

Do not rebase the history - the repository becomes too large otherwise
and we need to be able to delete old branches at times.

-----------------------------------------------------------------------

Working with this repo on GitHub
--------------------------------

By convention, `origin` points to your fork and `upstream` points to the
original repository.

First, fork the repo, following this guide:
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo

Then clone your fork to your PC:

    git clone git@github.com:$YOUR_GITHUB_ACCOUNT/xfce4-branding-openSUSE.git

and add the original repository as remote:

    cd xfce4-branding-openSUSE
    git remote add upstream https://github.com/openSUSE/xfce4-branding-openSUSE.git

Fetch the original content and create a branch for your work:

    git fetch upstream
    git checkout -b my-change upstream/main

Now you can work with your local branch as you normally would.

To commit your changes and push them to your fork, do:

    git commit -m "A useful description (eventually boo#NR) describing what changed"
    git push -u origin my-change

(use `git commit -a` to include all modified files)

Then open a pull request against `openSUSE/xfce4-branding-openSUSE`,
as described here:
https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork

If you want to sync with upstream changes, do a:

    git fetch upstream
    git merge upstream/main
