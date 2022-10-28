This instruction helps you to set up a local-dev environment for testServer. 

# Minimum requirements
- Python: 3.6.9

# Set up the correct python version on Mac
If you don't have python 3.6.9 on your Mac, install pyenv. It allows you to run multiple versions of python on the same machine
1. Update brew 
   > `$ brew update`
1. Install pyenv using brew
   > `$ brew install pyenv`
1. Install python 3.6.9 via pyenv. Trouble installing a python version via pyenv, try [unable to install python x.x.x on macox 11
](https://github.com/pyenv/pyenv/issues/1740#issuecomment-738749988)
   > `$ pyenv install 3.6.9`

# Set up the repository
1. Go to a directory for the project
   > `$ cd /somePath`
1. Clone the testServer repository from GitHub
   > `$ git clone git@github.com:QueriumCorp/testServer.git`
1. Change to the repo
   > `$ cd testServer`
1. Create a python vesion file
   > `$ pyenv local 3.6.9`
1. Create a virtual environment for the project. More information on why we need it: [Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html)
   > `$ python3 -m venv venv`
1. Activate the virtual environment
   > `$ source venv/bin/activate`
1. Install the required modules for the project
   > `$ pip install -r requirements.txt`
1. Create .env file. Please ask Evan about it
1. ..... CODING .....
1. Run the program
   > `$ python main.py`
1. Deactivate the virtual environment
   > `$ deactivate`

NOTE:  If you install any additional modules make sure that they are compatible with the python version that is running on the host ai server. It is recommended to install the new modules on an ai server first. Then install the same version locally. Some useful commands to see modules
* Upgrade pip
   > `$ pip install --upgrade pip`
* Install new modules
   > `$ pip install aNewModuleName`
* Freeze modules into a requirement file after installing new modules
   > `$ pip freeze > requirements.txt`
* See installed modules
   > `$ pip list`