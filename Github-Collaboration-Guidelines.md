1. Properly install necessary tools and clone the repo to your computer.
2. Visit the Projects tab, specifically the [Tech board](https://github.com/lucyktan/magic-mondays/projects/1).
* Create card.
* Convert card to issue.
* Assign the issue to yourself or another team member.
3. Create a branch, ideally in this format: `<your name>-<feature>-<issue number>`, like this: 
* `git branch sam-submitbutton-3`
4. Switch to your branch: `git checkout sam-submitbutton-3`
5. Develop the feature.
6. **Write tests for the feature**. Ensure they are passing, and ideally close to 100% coverage of the files you modified.
* `jest --coverage`
7. Ensure all files are staged: `git add . `
8. Push your changes: `git push origin sam-submitbutton-3`
9. Open a pull request for your branch. Make sure to reference the issue number(s) in the comments of the pull request, like this: `issue #3`.
10. Wait for other team members to review your code. They may request changes if your code isn't working for them, if they have questions about your code, if your code is difficult to read/maintain, etc. Make sure to revisit the pull request page to view their comments.
11. Address the requested changes by fixing them on your branch, and committing and pushing the changes to your branch. Please do not merge or close the pull request at this point, as your reviewer may still request further changes if your code is not fixed yet. 
12. Wait for your reviewer to approve your changes and the pull request.
13. Once the pull request is approved, you may merge your branch into master by clicking on "Merge" or "Squash and Merge" at the bottom of the pull request page.
14. Close the issue and move it to the Merged/Done column on the Tech project board..

