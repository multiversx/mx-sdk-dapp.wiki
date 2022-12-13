# Welcome to the project wiki!

### Contributing:

1. Create a new branch with your initials followed by the issue resolved 

   Example: John Smith resolves toast display issues, so the branch will be named: `js-toast-display`

2. Push as many commits as needed on this branch 

   Note: Each commit starts with a Capital letter and describes what it resolved at present tense ([Reference](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project))

3. Run `yarn test` and `yarn build` commands when everything is ready

4. Open a PR from your branch to development

5. Copy the PR number and add a [short description](https://keepachangelog.com/en/1.0.0/) in the `CHANGELOG.md` under _Unreleased_ section

6. Submit your PR

7. Once the PR is approved, merge with `Squash & Merge` leaving only the main comment

8. Feature branch will be automatically deleted by GitHub

***
### Publishing

9. Synchronise development with `git pull` locally

10. Synchronise and `merge master` into `development` locally

11. `Push` development into `origin/development`

11. Create a new PR from `development` to `master` 

12. Update CHANGELOG.md by creating a new version entry, containing all rows under _Unreleased_ section. Make sure to:
* update version
* update PR number
* update date

13. `Commit` changes into `development`

14. Run `npm version NEXT_VERSION_NUMBER` command

15. `Push` development into `origin/development`

16. After PR gets approved, `merge` it with `Create Merge Commit`

17. `Pull` master locally and run `yarn test` and `yarn build` commands

18. Run `npm run publish-package`

