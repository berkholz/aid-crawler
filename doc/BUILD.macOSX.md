For executing the application on macOSX you can follow this explanation.

We assume that you use a [virtual python environment](https://docs.python.org/3/library/venv.html) and you have installed [brew](https://brew.sh/de/). 

# Install brew
For the installation of brew, visit [brew homepage](https://brew.sh/).

# Install needed Packages
For running the application on macOSX you need some packages installed:
```
brew install git python python-tk
```

# Check out the repository
Now you have to check out the git repository:
```
cd /path/to/your/gitrepos/
git clone https://github.com/berkholz/aid-crawler.git
```

# Create the virtual python environment (venv)
We are using a virtual environment to get all needed packages right in your environment.

First we create the virutal environment:
```
# change to the git repository
cd /path/to/your/gitrepos/aid-crawler/

# create the virtual environment
python3 -m venv ${PWD}/.venv

# load the virtual environment
source ${PWD}/.venv/bin/activate
```

# Install python packages in your venv
And then installing the python packages:
```
# install python modules
pip install -r requirements.txt
```
> [!IMPORTANT]
> When not allready done before, you have to load the venv first:
> ```
> source ${PWD}/.venv/bin/activate
> ```
