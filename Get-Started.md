This instruction helps you to set up a local-dev environment for jsonToCacheQueue. 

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
1. Clone the jsonToCacheQueue repository from GitHub
   > `$ git clone git@github.com:QueriumCorp/jsonToCacheQueue.git`
1. Change to the repo
   > `$ cd jsonToCacheQueue`
1. Create a python vesion file
   > `$ pyenv local 3.6.9`
1. Create a virtual environment for the project. More information on why we need it: [Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html)
   > `$ python3 -m venv venv`
1. Activate the virtual environment
   > `$ source venv/bin/activate`
1. Install the required modules for the project
   > `$ pip install -r requirements.txt`
1. Create .env file 
   > ```
   > # Database credentials. Please ask Kent or Evan about it
   > DB_HOST = "xxx.xxx.xxx.xxx"
   > DB_USER = "xxxxx"
   > DB_PASS = "xxxxx"
   > DB_NAME = "xxxxx"
   > # Timed-out response.json files are written in DIR_CACHE_QUEUE on an AI server by StepWise. jsonToCacheQueue monitors this directory for any new caching tasks
   > DIR_CACHE_QUEUE = "/tmp/cacheQueue"
   > # Default table values
   > CACHE_SETTINGS = "/Users/evan/Documents/work/querium/coding/python/jsonToCacheQueue/settings/dev.json"
   > # Define the host name. The value depends on which ai server is the host
   > # NOTE: values can be dev, ai01, ai02, ai03, or ai04
   > HOST_NAME = "dev"
   > # The CommonCore path
   > COMMONCORE_PATH = "/Users/evan/Documents/work/querium/coding/mma/CommonCore"
   > # Run the program every SLEEP_TIME seconds
   > SLEEP_TIME = 60
   > ```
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