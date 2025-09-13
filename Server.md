How to start the websockets server
- `ssh root@137.184.228.22` or `ssh root@ocb.ryandeba.com`
- `cd /var/opt`
- `source env/bin/activate`
- `flask run`

If you get an error saying "Port 5000 is in use by another program", that means the flask server is already running. If you want to kill the currently running flask server, take these steps:
* Run `ps aux | grep "flask run"` to find the PID. It should look something like this, I've added a red box for where to find the PID:
<img width="1549" height="84" alt="image" src="https://github.com/user-attachments/assets/de87b549-4d0e-4b6a-beef-ca30776edad9" />
* Run `kill {pid}`, replacing "{pid}" with the value from the previous step (`kill 1128546` in the example from the image)
* You should now be able to start the server with `flask run` without the port already in use error.