For building the windows binary you can follow this explanation.

We assume that you use a [virtual python environment](https://docs.python.org/3/library/venv.html).

# Install needed Packages
To run the application you need some packages installed:
* python-tk

# Check out the repository
For cloning the git repository you have to open a command prompt and type the following commands:
```
cd \path\to\your\gitrepos\
git clone https://github.com/berkholz/aid-crawler.git
```

# Create the virtual python environment (venv)
We are using a virtual environment to get all needed packages right in your environment.

First we create the virtual environment in the python app (powershell):
```
# change to the git repository
cd C:\path\to\your\gitrepos\aid-crawler\

# create the virtual environment
py -m venv .\.venv

# load the virtual environment
.\.venv\Scripts\activate.ps1
```

# Install python package in your venv
And then installing the python packages (powershell):
```
# install python modules
pip install -r requirements.txt
```

> [!IMPORTANT]
> When not allready done before, you have to load the venv first:
> ```
> # change to the git repository
> cd C:\path\to\your\gitrepos\aid-crawler\
> 
> # load the virtual environment
> .\.venv\Scripts\activate.ps1
> ```
