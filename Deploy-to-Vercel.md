What we need
1. Github Account
2. Github CLI on your computer
3. Vercel Account

Steps

1. Mirror KidbrightAI app to our GitHub.
2. Create Vercel Project
3. Set Vercel project to use our mirrored repository
4. Deploy 


# Prepare a repository for Kidbrigh

Create new GitHub repository 

![](https://github.com/fllay/aiBasix/blob/94e07f84fe11e1aad67f59dd5b9fd1442e46fcf9/gitHubNew.png)
 

Enter repository name

![](https://github.com/fllay/aiBasix/blob/94e07f84fe11e1aad67f59dd5b9fd1442e46fcf9/gitHubNew2.png)

and stop here and copy the repository name `https://github.com/fllay/frontend.git`. We will use this link later for GitHub repository mirroring.


![](https://github.com/fllay/aiBasix/blob/94e07f84fe11e1aad67f59dd5b9fd1442e46fcf9/gitHubNew3.png)



# Mirror repository

First of all, install GitHub Desktop [here](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop) and authenticate your account [here](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/authenticating-to-github)

open Git bash

Create a project directory

`mkdir projects`

change to the project directory

`cd projects`

git clone KidbrightAI app from KidbrightAI GitHub

`git clone https://github.com/KidBrightAI/front-end.git`

`cd front-end`


Now we mirror the repository to our repository using 

`git push --mirror https://github.com/EXAMPLE-USER/NEW-REPOSITORY.git`

We will use the link that we copied earlier.

`git push --mirror https://github.com/fllay/frontend.git`

The output will be something like

```
$ git push --mirror https://github.com/fllay/frontend.git
Enumerating objects: 1016, done.
Counting objects: 100% (1016/1016), done.
Delta compression using up to 8 threads
Compressing objects: 100% (510/510), done.
Writing objects: 100% (1016/1016), 74.11 MiB | 6.66 MiB/s, done.
Total 1016 (delta 492), reused 1016 (delta 492), pack-reused 0
remote: Resolving deltas: 100% (492/492), done.
To https://github.com/fllay/frontend.git
 * [new branch]      main -> main
 * [new reference]   origin/HEAD -> origin/HEAD
 * [new reference]   origin/main -> origin/main
```

We can now check our repository to see all files are now in our repository

![](https://github.com/fllay/aiBasix/blob/cdabf150850abb0fa547bab49004ed2d1f6bf983/gitHub4.png)



