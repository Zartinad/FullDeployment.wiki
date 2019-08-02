We'll now configure NGINX to reverse proxy our ports for the server and react app.

#### 1. Run the following command below. When you have run this command, you'll notice that accessing every location but /PHPMyAdmin from your ip address will return an error 403 page.
```
sh setupNGINX.sh
```

[Next Step: 3. Backend Setup](https://github.com/zartinad/fulldeployment/wiki/backend-setup)