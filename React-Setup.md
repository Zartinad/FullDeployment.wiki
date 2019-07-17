Below are some gotchas when working on your react project.

* Move your react project to the FullDeployment folder. This can be done by simply git cloning your project to the folder
`git clone [your-repo]` for example `git clone https://github.com/Zartinad/mk_dashboard.git`

* Because the react-app is being hosted at the \dashboard path, it is important that you set your router's base name to \dashboard. If it is not set that way, routing/links in the application may not work as intended.

You can refer to mk_dashboard/src/App.js. Note that I set the basename to "/dashboard". The other pages are then accessed as "/dashboard/Login", "dashboard/SignUp", "dashboard/Forgot"
```
function App() {
  return (
    <div className="App">
      <Router basename="/dashboard" >
        <Route exact path="/" component={withRouter(Login)} />
        <Route path="/Login" component={withRouter(Login)} />
        <Route path="/SignUp" component={withRouter(SignUp)} />
        <Route path="/Forgot" component={withRouter(Forgot)} />
      </Router>
    </div>
  );
}
```

* You wanna make sure that it is possible to run `npm run build`. The scripts in this project will run that command and copy over the production build folder to \var\www\.

**0. [React/Vue Setup](https://github.com/zartinad/fulldeployment/wiki/react-setup)**
1. [installDependancies.sh](https://github.com/zartinad/fulldeployment/wiki/install-Dependancies)
2. [dashboardBuild.sh](https://github.com/zartinad/fulldeployment/wiki/dashboard-Build)
3. [nginxConfig.sh](https://github.com/zartinad/fulldeployment/wiki/nginx-Config)


