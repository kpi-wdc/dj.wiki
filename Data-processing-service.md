# Data processing service

***

With the help of data processing service, which can be accessed via URL localhost:8080/api/data/process, it is possible to send request for data processing to one of the predefined modules.

All the modules are located under `proc/` directory and are implemented as usual `node.js` modules. Entry points to the modules are described in `config/executables.js` file, where logical name of a module maps to its enty point.

To pe
