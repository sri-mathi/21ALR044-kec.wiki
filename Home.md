# Git/Github

* Initially check for the git version in your system by running the following command in the command prompt.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/f30831d7-24e3-48bd-8336-e4cfee606fc3)

* Create a folder named git-demo-kec
* open the new terminal inside the folder
* run "git init" command in the terminal
* **git init**: Initializes a new, empty Git repository in the current directory, creating a `.git` subdirectory with all the necessary metadata.
* Folder .git may hidden. To view hidden items, navigate to **Views** -> **Show** -> **Hidden items**, and the `.git` folder will become visible.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/d0c9f8ee-91ac-4c09-ae21-ac90bf217030)


* Create a text file inside the git-demo-kec folder. The text file holds the content of the name and roll number of the student.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/6e8bb1ce-6a50-4b70-8930-953dde7d3289)

* To add a file to the staging area, use the command:
  git add <file name>

* Before making your first commit, it's important to configure your Git user details with the following commands:
1. Set your username:
   git config --global user.name "<username>"

2. Set your email address:
   git config --global user.email "<useremail>"

* These settings ensure that your commits are attributed to you. Once configured, you can commit your changes with a descriptive message:
  git commit -m "detail"

* This sequence prepares your file for tracking, sets your identity for commits, and records your changes with a meaningful message.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/574ec31a-be1c-470b-8aff-40f847eb9add)

* **git branch **by itself lists all branches.

* **git branch -M main** renames the current branch to main, forcing the rename if necessary. This is commonly used to change the default branch name from master to main, aligning with newer conventions in Git.


![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/d6f37eb8-c17c-4e8c-b3b1-abd9229ec444)

* **Add the Remote Repository:**
   git remote add origin https://github.com/sri-mathi/21ALR044-kec.git.
   This adds a remote repository named origin with the specified URL.

* **Push and Set Upstream Tracking:**
   git push -u origin main.
   This pushes your local main branch to the remote main branch on the origin repository and sets the upstream tracking for easy future pushes and pulls.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/e0bb608d-b5da-4774-a210-d1f656a0903e)

* Now you can find your text file in your respective directory. 

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/7e625e85-4f3d-45ba-a8a1-d279b8a7cde9)

* **git log:** Displays the commit history of the current branch, showing commit hashes, authors, dates, and messages.

* **git status:** Shows the current state of the working directory and staging area, indicating changes that are staged, unstaged, and untracked.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/3b0e2bda-de7c-44be-952f-c54020aacb33)

* To enable a branch protection rule in GitHub, navigate to Settings -> Branches, then in the Branch name pattern field, type "main". Finally, enable the option to "Require a pull request before merging".

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/1e9aab40-1d45-45b4-851e-64159eb1dcc1)

* git checkout -b dept-branch creates a new branch named dept-branch and switches to it. It helps in isolating your changes and organizing your work more efficiently. Then modify your text file, repeat the process of add, commit, and push to the respective git repository.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/740a658f-4412-47e7-b457-c25796175d02)

* git checkout -b dept2-branch creates another branch named dept2-branch and switches to it. It helps in isolating your changes and organizing your work more efficiently. Then modify your text file, repeat the process of add, commit, and push to the respective git repository.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/67aa1cef-434d-46ae-8fc9-509ea2e42d8d)

* Open the pull request option in your corresponding repository.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/2a05a7c8-5d1c-403f-aec8-b8eac4bab081)

* Select the option "New pull request" 

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/741b6847-2164-4f03-afea-95bd10a20a8b)

* Now select any one of the newly created and compare that with the base main branch. Then select the option "view pull request" to make the request.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/510f55ae-9095-41b7-8769-86235583ca59)

* As we enabled the branch protection rule in GitHub, so direct pull request to the main branch is blocked. You need someone on your team to verify and approve your request.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/83d295b4-4458-4e12-94fe-d1a629350461)

* To add persons to your team, first go to the settings, then to the collaborators. Now you can add anyone with the help of the gitHub user name.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/8c37b16f-c738-49e0-a404-19cb0b05b178)

* After they will accept your invitation and view your pull requests.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/b11d19a3-daa6-4a31-ba6e-e93f9043bcf6)

* They will then verify your changes and approve the request to change the contents in the main branch.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/f5c7d99d-e00f-4ddb-80ba-ac3d09ef68e9)

* Once they approve, you will then be able to merge the pull request. Now the changes will be updated.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/290ed55b-dab7-4377-9fab-b1ed828a7c8a)

* Finally you can see the updated changes in your text document located in the main branch. Here the new row named number was added additionally after the pull request.

![image](https://github.com/sri-mathi/21ALR044-kec/assets/93507215/33359b85-50bb-44f9-af2c-e9e60a682765)

* Above are the some of the basic git commands and methods to create a pull request.

