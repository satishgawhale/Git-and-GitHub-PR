# GitHub Pull Requests and Team Collaboration
In LAB 8, we learned Git branching. In LAB 9, we learned Git merge and merge conflicts.

Now let's understand how developers collaborate using GitHub Pull Requests (PRs).

In real companies, developers usually don't directly push their feature code into the production branch. They create Pull Requests so other developers can review their changes before merging.

Beginner level
 Git + GitHub

1. What is a Pull Request?
A Pull Request is a request to merge changes from one branch into another branch.

For example:
- main contains the stable application.
- You create feature-login.
- You write login functionality.
- You push feature-login to GitHub.
- You create a Pull Request asking to merge feature-login into main.
- Your team reviews and approves the changes.
- The PR is merged.
id529.github.io


Simple definition: A Pull Request is a way to propose, discuss, review, and merge code changes.
2. Understand the workflow
1. Create a feature branch
   git switch -c feature-login
2. Write code and commit
   git add .
   git commit -m "Add login feature"
3. Push the branch to GitHub
   git push -u origin feature-login
4. Create a Pull Request
   
   Select feature-login as the source and main as the target.
5. Review and approve
   
   Team members check the code and provide feedback.
6. Merge the Pull Request
   
   The approved changes become part of main.

3. Open your GitHub repository
Open GitHub in your browser:
Open GitHubNavigate to the git-practice repository you created in LAB 6.

Your repository URL should look like:
https://github.com/YOUR_USERNAME/git-practice


You should see your project files and the main branch.
4. Switch to your feature branch
Open Git Bash.

Navigate to your original repository:
cd ~/git-practice


Check the branches:
git branch


You should have:
  feature-login
  feature-payment
* main


Switch to the login branch:
git switch feature-login


Check the files:
ls


You should see login.txt along with your original project files.
5. Push your feature branch to GitHub
Previously, we pushed the main branch to GitHub.

Now we will push a feature branch.

Run:
git push -u origin feature-login


Expected output will look similar to:
Enumerating objects: ...
Counting objects: 100% ...
Writing objects: 100% ...
To https://github.com/YOUR_USERNAME/git-practice.git
 * [new branch]      feature-login -> feature-login
branch 'feature-login' set up to track 'origin/feature-login'.


What does this command mean?
Part	Meaning
git push	Upload commits
-u	Set upstream tracking
origin	GitHub remote
feature-login	Branch to upload
Now your feature branch exists on GitHub.
6. Create a Pull Request on GitHub
Go to your GitHub repository in the browser.
github.com


Follow these steps:
1. Open your repository.
2. Look for the notification suggesting you compare and create a Pull Request for feature-login.
3. Click Compare & pull request.
4. If the notification isn't available, open the Pull requests tab.
5. Click New pull request.
6. Select the branches:
- Base: main
- Compare: feature-login
yjh-jm.github.io


7. Click Create pull request.

Enter a title:
Add login feature


Enter a description:
This pull request adds the initial login feature implementation.


Click Create pull request.
Pull Request created
7. Understand the Pull Request page
After creating the PR, GitHub displays a page containing several sections.
softwaresaved.github.io


Section	Purpose
Conversation	PR description and discussion
Commits	Commits included in the PR
Checks	Automated test and CI results
Files changed	Code differences
Reviewers	People asked to review the changes
The Files changed tab is especially important.

It shows exactly what was added, removed, or modified.

For example, your login.txt file should appear as a new file.
8. Understand code review
In real companies, another developer reviews your Pull Request.

A reviewer may:
- Check whether the code works.
- Identify bugs.
- Check coding standards.
- Suggest improvements.
- Request changes.
GitHub supports three common review outcomes:
Approve

The reviewer approves the changes.
Comment

The reviewer provides feedback without approving or requesting changes.
Request changes

The reviewer asks the developer to make changes before merging.

For your own practice repository, you may be able to merge your PR yourself, depending on repository settings and branch protection rules.
9. Merge the Pull Request
Once the changes are ready, open the Pull Request.

You should see a button labelled:

Merge pull request

Click it and confirm the merge.
fluxnet-open-source.readthedocs.io


GitHub commonly offers three merge methods:
Method	Explanation
Create a merge commit	Preserves the branch history with a merge commit
Squash and merge	Combines the PR commits into one commit
Rebase and merge	Replays commits onto the target branch
For now, understand the default merge option: Create a merge commit.

After merging, GitHub displays a message that the Pull Request was successfully merged.
10. Delete the merged feature branch
After merging, GitHub may show a Delete branch button.

You can use it to delete the remote feature branch.

You can also delete your local branch from Git Bash.

First switch to main:
git switch main


Update your local main branch:
git pull origin main


Then delete the local login branch:
git branch -d feature-login


Expected output:
Deleted branch feature-login


If Git refuses because it doesn't consider the branch fully merged, don't force-delete it without checking the history first.
11. Push the payment branch and create another PR
Let's publish your other feature branch.

Switch to it:
git switch feature-payment


Push it:
git push -u origin feature-payment


Now go to GitHub and create another Pull Request:
- Base: main
- Compare: feature-payment
- Title: Add payment feature
Review the changes and merge the PR.

This is how teams can work on multiple features independently and combine them through Pull Requests.
12. Important Git commands from this lab
Command	Purpose
git switch feature-login	Switch branch
git push -u origin feature-login	Push feature branch
git fetch origin	Download remote updates
git pull origin main	Update local main
git branch -d feature-login	Delete safely merged local branch
git branch -r	List remote-tracking branches
git branch -a	List all local and remote-tracking branches
13. Real-world DevOps workflow
Here is how GitHub Pull Requests fit into a typical DevOps pipeline:
codeby.net


1. Developer creates a feature branch.
2. Developer commits and pushes code.
3. Developer creates a Pull Request.
4. GitHub Actions or another CI tool runs automated tests.
5. Reviewers inspect the code.
6. The PR is approved and merged.
7. The CI/CD pipeline builds the application.
8. The deployment pipeline releases it to the appropriate environment.
Interview tip: A Pull Request is not the same thing as deployment. Merging code and deploying an application are separate operations, even when automated pipelines connect them.
14. GitHub interview questions
Q1. What is a Pull Request?

A request to merge changes from one branch into another, with an opportunity for discussion and code review.

Q2. What is the difference between Git merge and Pull Request?

Git merge is a Git operation. A Pull Request is a GitHub collaboration feature used to review and propose changes before merging.

Q3. What is the base branch?

The branch that receives the changes, usually main.

Q4. What is the compare branch?

The branch containing the proposed changes.

Q5. What is squash and merge?

It combines the commits from a Pull Request into one commit on the target branch.

Q6. What happens if a reviewer requests changes?

The developer updates the feature branch and pushes new commits. The Pull Request updates automatically.
