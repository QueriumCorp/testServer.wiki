This instruction helps you to set up a local-dev environment for testServer. 

# Minimum requirements
- MacOS: 10.13 or higher
- Python: 3.5 or higher
- git: 2.31.0 or higher

# Setup
1. Go to a directory for the project
   > `$ cd /somePath`
1. Clone the testServer repository from GitHub
   > `$ git clone git@github.com:QueriumCorp/testServer.git`
1. Create a virtual environment for the project. More information on why we need it: [Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html)
   > `$ python3 -m venv /testServer/.venv`
1. Change to the testServer directory
   > `cd testServer`
1. Activate the virtual environment
   > `$ source .venv/bin/activate`
1. Install the required modules for the project
   > `$ pip install -r requirements.txt`
1. ..... CODING .....
1. *If you install any additional modules for the project, update the requirements.txt. Important: read the footnote!
   > `$ pip freeze > requirements.txt`
1. Deactivate the virtual environment
   > `$ deactivate`

*The testServer service can be hosted on any of the ai servers. Currently, ai00 (swProd00) and ai03 (swProd03) are hosting a testServer service. If you install any additional modules make sure that they are compatible with python version on the ai servers. It is recommended to install the new modules/packages on ai00 and ai03 first. Then install the same version locally. Use the following command to see modules and their version

`$ pip list`