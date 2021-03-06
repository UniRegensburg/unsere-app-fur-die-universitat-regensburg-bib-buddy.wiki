# Language
* Code is written in Java.
* The BibBuddy App uses German as the main language. 
* English is used for coding, comments, issues, commits and branches.
* Commits are written in the present.
* Functions and variables should get suitable names.

# Branch 
* For each feature, matching features or bugfix a new branch is created.
* Each branch should get a suitable name.
* The default branch is the `dev` branch so that it is harder to accidentally merge to the `main` branch especially when a Pull Request is created.
* Branch protection rules were added to the `dev` and `main` branch. At least one approval from a reviewer is needed to merge code to the `dev` or `main` branch.

# Pull Request
* For each Pull Request at least one reviewer is selected to review the code.
* The reviewer checks if the code contains errors and follows the coding standards.
* Pull Requests should be reviewed within three days except when there is an exam.
* After approval the Pull Request creator or reviewer is allowed to merge the Pull Request. 
* Pull Requests should follow this template:

**Description**

Description of what was implemented.

**Affects**

Which main parts the Pull Requests affects.

**Notes for Reviewer**

What the reviewer should do.


# Github Actions
* Checkstyle is used to do static code analysis.
* For each Pull Request to the `dev` branch Github actions is used to check if checkstyle was applied, if the tests run successfully and if an APK can be created and uploaded.
* When pushing on the `main` branch a release with tag is created and an APK gets uploaded.
