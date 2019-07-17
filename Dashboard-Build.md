**Description**: This will build the production build folder of your react application

**Run the script:** `sh dashboardBuild.sh [dashboardFolder]`. 

For example `sh dashboardBuild.sh mk_dashboard`

**Output:** Once the script has finished building the production build, it should show the following at the end of the terminal screen
```
The project was built assuming it is hosted at the server root.
You can control this with the homepage field in your package.json.
For example, add this to build it for GitHub Pages:

  "homepage" : "http://myname.github.io/myapp",

The build folder is ready to be deployed.
You may serve it with a static server:

  npm install -g serve
  serve -s build

Find out more about deployment here:

  https://bit.ly/CRA-deploy

```
Notes: Sometimes it may fail due to memory issues. If so compile the build folder and git clone again

0. [React/Vue Setup](https://github.com/zartinad/fulldeployment/wiki/react-setup)
1. [installDependancies.sh](https://github.com/zartinad/fulldeployment/wiki/install-Dependancies)

**2. [dashboardBuild.sh](https://github.com/zartinad/fulldeployment/wiki/dashboard-Build)**

3. [nginxConfig.sh](https://github.com/zartinad/fulldeployment/wiki/nginx-Config)