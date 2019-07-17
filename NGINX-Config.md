**Description**:  This will create a NGINX config file called main that would allow people to access the dashboard. Your react folder will also be copied /var/www/

**Run the script:** `sh nginxConfig.sh [ipAddress] [dashboardFolder]` where `[ipAddress]` and `[dashboardFolder]` are replaced accordingly. 

For example, `sh nginxConfig.sh 165.227.35.11 mk_dashboard`

**Output:** 
```
/etc/nginx/sites-available/main
ln: failed to create symbolic link '/etc/nginx/sites-enabled/main': File exists
unlink: cannot unlink '/etc/nginx/sites-enabled/default': No such file or directory
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
Dashboard available in 
165.227.35.11/dashboard

```
**Note**: The lines below should not be of concern. It only appears when you run this script multiple times as the default file will be removed after the first time the script is ran
```
ln: failed to create symbolic link '/etc/nginx/sites-enabled/main': File exists
unlink: cannot unlink '/etc/nginx/sites-enabled/default': No such file or directory
```

0. [React/Vue Setup](https://github.com/zartinad/fulldeployment/wiki/react-setup)
1. [installDependancies.sh](https://github.com/zartinad/fulldeployment/wiki/install-Dependancies)
2. [dashboardBuild.sh](https://github.com/zartinad/fulldeployment/wiki/dashboard-Build)

**3. [nginxConfig.sh](https://github.com/zartinad/fulldeployment/wiki/nginx-Config)**