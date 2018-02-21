## Instructions for pull requests

### First time only
1. Fork the target repo to your own account.
2. Clone the repo to your local machine.

[For a video tutorial, click here.](https://youtu.be/xX-C4fj8ETs)

### Creating a branch for your changes

1. Create an issue first by going to the [Issues section](https://github.com/dynamite8/resources-android-dev/issues)
2. Check out a new "topic branch" with the following naming convention with no spaces

  `git checkout -b <initial>_WIT-<issue #>_<short description>`

  Example: `git checkout -b jc_WIT-3_readme`

3. Push your topic branch to your fork with `git push` and copy the suggested git push command that follows.

  `git push --set-upstream origin <branch name>`

[For a video tutorial, click here.](https://youtu.be/U_ClKG8cviw)

### Making and committing changes

Your commit message should indicate the issue that you're working on.  This is very important so that once your PR is approved/merged, the process will automatically close or resolve the issue your PR fixes.

1. Make your changes and commit your changes to your branch.  See format and example below:

  `git commit -m "Fixes #<issue number>: <description>"`
  
   Example: `git commit -m "Fixes #3: Updated readme file"`

[For a video tutorial, click here.](https://youtu.be/Lkk8A_wbkIs)


### Creating a pull request

1. Use the diff viewer on GitHub to create a pull request via a discussion.

[For a video tutorial, click here.](https://youtu.be/lOvOEQdWQvw)


### During code reviews

1. Make any requested changes from code reviews.
2. Commit your changes to your branch. Your commit message can be anything related to your changes. Example: `git commit -m "Code review"`
3. Push your changes. `git push`


### Squashing commits

Note that you may have several commits and that is perfectly fine.  Many more commits can happen after folks do code reviews on your PR.  So on the final step when you are ready to merge, be sure to squash your commits into the first commit that you've created above with the issue number.

1. Copy the last hash value before your "Fixes issue#..." commit message.
2. Do an interactive rebase `git rebase -i <hash value>`
3. For every line except the first, you want to replace the word "pick" with the word "squash".
4. Save your changes and it will prompt you for the updated commit message for all the squashed commits in addition to your first commit.  You can leave it as the message on the first commit.


### Steps to rebasing

Your pull requests can become stale very quickly as they were based on a forked copy at one time.

1. Add the official repo as a remote (first time only)
   `git remote add wit https://github.com/dynamite8/resources-android-dev.git`
2. Fetch the latest version of master
   `git fetch wit`
3. Perform rebase, but make sure you are on the branch you want to rebase
   ```
   git checkout <your branch name>
   git rebase wit/master
   ```
4. Resolve any conflicts if any by checking `git status` and do `git rebase --continue` when you are done resolving the conflicts.
5. Upload your changes to the repo `git push -f`


## Reference

[How to Rebase a Pull Request](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request)
