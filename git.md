### Git vs Github

Git is a memory that saves the progress of your project that is stored locally.

Git = local save system
Github = Website that we upload our local save system so that other people can see and download

1. Initialize git in a folder

Suppose you're in ~/user/folder, if you type git init </br>
```
git init
```
Then, git will initialize an empty repository for current directory.

```
git add index.html (save a specific file)
git add . (save all files in folder)
```


```
git commit -m 'save index.html'
(commit the changes and adds a message)
```

Use git log to view what did we do
```
git log
```

Use git checkout and hash code to go back to progress

```
git checkout <progress hash>
```

---
### Github

```
(create the git repository)
git remote add origin https://github.com/yeminoo-dev/foldername.git
```

```
(push the origin to the master branch)
git push -u origin master
```
Note that cwd has to be the folder that you want to upload