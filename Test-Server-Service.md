# Introduction
Test server is a systemd service on swProd00 (and other ai servers).

# Location
Test server repo is located at `/home/webappuser/evan/repos/testServer`

# Installation
Follow these steps to create a systemd service for the test server.

1. Create a symbolic link
    > `$ sudo ln -s /home/webappuser/evan/repos/testServer/main.py /usr/local/bin/testServer`
2. Make the server executable
    > `$ sudo chmod +x /home/webappuser/evan/repos/testServer/main.py`
3. Get git ignore the file mode (chmod)
    > `$ git config core.fileMode false`
4. Copy the service unit (.service) file to the following locations. The file describes how systemd manages testServer as a service. [More on Unit Files](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)
    > `$ sudo cp /home/webappuser/evan/repos/testServer/testServer.service /lib/systemd/system/`

    > `$ sudo cp /home/webappuser/evan/repos/testServer/testServer.service /etc/systemd/system/`
5. Change the service file permission
    > `$ sudo chmod 644 /etc/systemd/system/testServer.service`
6. Create .env file at `/home/webappuser/evan/repos/testServer`. An example can be found on swProd00. If you get stuck, ask Evan! 
7. Update .env for 
    > * the absolute paths of the files 
    > * the serverHost value
    > * the mmaVersion value
8. [Optional] If python3-pip isn't installed on the server, install it by the following step
    > `sudo apt install python3-pip`
9. Install the necessary modules if they are missing on the host server
    > `$ sudo python3 -m pip install -r requirements.txt` 

# Service commands
* Start
  > `$ sudo systemctl start testServer`
* Restart
  > `$ sudo systemctl restart testServer`
* Stop
  > `$ sudo systemctl stop testServer`
* Status
  > `$ sudo systemctl status testServer`
* Make sure the service starts after system reboot
  > `$ sudo systemctl enable testServer`

# Auto-Start on Boot 
* Enable the server on boot
  > `$ sudo systemctl enable testServer`

# Service log
* Check the log
  > `$ sudo journalctl -u testServer.service`

  > `$ sudo journalctl -f -u testServer.service`

# Troubleshoot
* If the test server service doesn't start after installation, make sure the location of the python3 is right in `/home/webappuser/evan/repos/testServer/testServer.service`. Follow step 3 and 4 in Installation. daemon-reload may be need as well.
To check the python3 location on swProd00
1. `$ ssh swProd00`
2. `$ Type python3`

* After updating an unit file, daemon may need to reloaded
  > `$ sudo systemctl daemon-reload`
