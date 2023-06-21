# Welcome!

## Current agile workflow

* Releases are monthly on the 1st
* Iteration sprints are two weeks long - two iterations per monthly release
* Releases go into the **[>>>NEXT RELEASE](https://github.com/orgs/climate-tech-handbook/projects/1/views/2)** GitHub Project board.
* Each iteration should include no more than 15 story points (we are still experimenting with this number)

## Steps for contributing code

1. Fork the repository
2. Add the main repository as an upstream remote
* `git remote add upstream https://github.com/climate-tech-handbook/climate-tech-handbook`
3. Create a New Branch and Updating from Upstream
* `git checkout main` Make sure we're on the main branch
* `git fetch upstream` Fetch the branches and commits from the upstream repo
* `git merge upstream/main` Merge the updates from upstream/main into the local main branch

4. Create a new branch for your feature or bug fix
* `git checkout -b your-branch-name` - (Replace 'your-branch-name' with your desired branch name)

5. Make changes. After you've made your changes, stage them for commit
* `git add -A` - Adds all changes files to the staging area

6. Commit your changes
* `git commit -m "Your commit message"`  (Replace 'Your commit message' with your message)

7. Push your branch to your forked GitHub repository
* `git push origin your-branch-name`

After this, you can go to your forked repo on GitHub and you'll see a button that says *Compare & pull request*

[![IMAGE ALT TEXT HERE](https://github.com/climate-tech-handbook/climate-tech-handbook/assets/1459051/3bc31309-4bed-4c63-8b21-9cefaff40660)](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)
