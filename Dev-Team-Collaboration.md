## Features, git branches and pull-requests
In this project, **features** are managed by **issue**-tickets on github Kanban board.
<br/>
Each dev works on his/her features on separate branches.
<br/>
<br/>
For example, Bob has assigned himself the ticket "user registration". 
<br/>
<br/>
On his local machine, he will go to the main branch(base branch) and `git pull` the latest code base. 
<br/>
<br/>
Then he will do `git checkout -b user-registration` to create a new branch 'user-registration', which is self-explanatory.
<br/>
<br/>
From now on, he's on his feature branch 'user-registration'. He can `git add`, `git commit` whenever he wants to keep track of his work.
<br/>
<br/>
To push his commits to github, he will do `git push origin user-registration`.
<br/>
<br/>
When Bob's done with development on the feature, he will create a pull request on github. In the description of the pull request, he describes what he has done, and he uses the magic word to link the pull request to the feature (aka issue-ticket): `Resolves #`. He assigns the pull request to his team-mate Alice for code review.
<br/>
<br/>
Alice will receive a github notification that Bob has created a pull-request. She will review the code, either on github directly by looking at the changed files, or she can do `git pull user-registration` to test out on her local machine.
<br/>
<br/>
Bob's codes are amazing, Alice validates the pull-request and merge the branch 'user-registration' to base code: main. Github will prompt her to delete the branch 'user-registration'. Alice does so, and the related issue-ticket will be automatically closed.
<br/>
<br/>
On her local machine, Alice will do `git checkout main` and `git pull` to make sure she now has the latest version of the base code.
<br/>
<br/>
Upon branch merged to main, Bob will also do `git checkout main` and `git pull` to make sure he now has the latest version of the base code.