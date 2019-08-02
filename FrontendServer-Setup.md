We'll now deploy the frontend server.

#### 1. Simply run the following command. Similar to the backend server setup, it will ask you for MySQL credential and information.

```
 sh setupFrontendServer.sh frontend-server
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
</details>

Like the backend server setup, there may be an error sign at the beginning but there is nothing to worry as the script is attempting to delete the old frontend server if it existed
![alt text](https://github.com/Zartinad/FullDeployment/blob/master/Tutorial_Pictures/frontenderror.png "Frontend Running")


Your terminal should show 3 applications running on pm2
![alt text](https://github.com/Zartinad/FullDeployment/blob/master/Tutorial_Pictures/frontendlive.png "Frontend Running")

[Next Step: 5. FrontendApp Setup](https://github.com/zartinad/fulldeployment/wiki/frontendapp-setup)
