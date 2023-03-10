1. Update branch develop from remote repository 
`git pull origin production`
2. Check and resolve conflicts if necessary
3. Create new branch from production `git checkout -b new_branch production`
4. Implement new functionality with multiple commits according to each working case
5. Push the branch to the GitHub repository `git push origin new_branch`
6. From Github, select new branch and create a Pull Request to develop branch and assign it to a collaborator.
7. Check the Pull Request
8. Once the Pull Request approved, and if there are no conflicts, make a merge of the new branch from Github ( this is done by the person who creates the pull request).
9. Remove the new branch from Github
10. In the local repository, go back to the develop branch. `git checkout production`
11. Update the develop branch in the local repository `git pull origin production -p`
12. Remove the new branch in the local repository `git branch -d new_branch`
