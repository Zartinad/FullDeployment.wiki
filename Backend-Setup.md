The following steps will deploy the backend and frontend servers on ports 3000 and 3001 respectively.

#### 1. Before we deploy the backend server, we need to set the ecosystem.config file with the appropriate credentials. If you're stuck refer to the dropdown below for some notes on the credentials

```
sh setupBackendEcosystem.sh transaction-methods
```

<details>
<summary>Credential Input Help</summary>
<br>
The table is in the order the credential asked from the script. 

\# | Credential | Notes |
--- | --- | ---
1 | mysql ip address | Leave blank (by hitting **ENTER** immediately) to autofill to your server's IP address or enter another IP address if desired
2| mysql user | This is what you set during the MYSQL install step. We suggested that it was set to **app**
3 | mysql user password | Password for user above
4 | mysql database | Use **live** for development purposes
5 | investment account | use **investment_user** for development purposes
6 | rake account | use **rake_user** for development purposes
7 | fx account | use **fx_user** for development purposes
8 | withdrawal account | use **withdrawal_user** for development purposes

For the following BTC and Clam inputs, you can leave empty unless you know them
</details>

#### 2. Next, deploy the server by using the following command
```
sh setupBackendServer.sh transaction-methods
```
Note, when you first run this command, you may see an error sign from the terminal. There is nothing to be concerned as the script was attempting to delete the servers if they existed.

![alt text](https://github.com/Zartinad/FullDeployment/blob/master/Tutorial_Pictures/backenderror.png "Backend Error")

What you should be looking for is the load_config and server up on pm2 at the end of the terminal screen
![alt text](https://github.com/Zartinad/FullDeployment/blob/master/Tutorial_Pictures/backendlive.png "Backend Running")

[Next Step: 4. FrontendServer Setup](https://github.com/zartinad/fulldeployment/wiki/frontendserver-setup)
