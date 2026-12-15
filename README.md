# aid-crawler
_aid-crawler_ is a rewritten component of [Aid](https://github.com/berkholz/Aid). The _aid-rawler_ component is responsible for crawling the download websites of the software, extracting the informations for downloading and verifiying. It is implemented with Python as a web service. 

For every software you have to implement a module for extracting the needed informations. If you want to see which module is yet implemented, you may take a look in the [modules directory](./modules). For implementing a module tkae a look at [doc/MODULES.md](./docs/MODULES.md). If you have implemented a new module, let me know or make a push request.

The following sequence diagram shows the process of the aid-crawlers components:

![rendered UML sequence diagram of aid-crawler component](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/berkholz/aid-crawler/refs/heads/main/doc/crawler_sequence.puml)

[Link to diagram source.](./doc/crawler_sequence.puml)

# Requirements
For running the aid-crawler you have to install the python libraries and some os specific components. For more informations take a look at 
* [Build for MacOSX](./doc/BUILD_MACOSX.md).
* [Build for Ubuntu](./doc/BUILD_UBUNTU.md).
* [Build for Windows](./doc/BUILD_WINDOWS.md).

# Testing or debugging
For tetsing purposes there is a REST API implemented with [Swagger](https://swagger.io/open-source/swagger-ui/). 

The REST API is accessable under [http://<YOUR_HOSTNAME>/apidocs/](http://<YOUR_HOSTNAME>/apidocs/).

When testing on a local machine: [http://127.0.0.1:55000/apidocs/](http://127.0.0.1:55000/apidocs/)

# Setup aid-crawler
You can setup the web service to your needs by editing the [setting.py](./settings.py). 

# Running
To run the application:
```
# change to the git repository
cd /path/to/your/gitrepos/aid-crawler/

# load the virtual environment
source ${PWD}/.venv/bin/activate

# run the application 
python3 main.py
```