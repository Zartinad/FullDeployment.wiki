The following scripts will set up your server to be ready for development and deployment:

1. First, let's clone the repository and cd into it

```
git clone https://github.com/Zartinad/FullDeployment.git
cd FullDeployment
```

2. To push changes from the server we need to set the git username and password. Replace [username] or [email] as desired, or leave blank to be filled with server information

```
sh setupGit.sh [username] [email]
```

3. Next, we're going to clone the repos for the project. The arguments of the script are the branches for the backend server, frontend server, then frontend app

```
sh cloneRepos.sh feature-multiple-currency develop develop
```

4. We'll now allocate more ram for the server by swapping some harddisk space for ram. Your server is expected to shutdown.

```
sh swapFile.sh
```

5. Lets connect back to the server and cd back into FullDeployment

```
cd ~/FullDeployment
```