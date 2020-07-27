Project
|
|__code
|   |
|  ...
|__data
|
|__


The tool will treat the current working directory as the main "project" directory. It will create a code, data, and output directories.  The python files generated that correspond to each cell in the notebook/stage in the dvc pipeline are stored under the code directory. Objects and variables that are serialized and used as dependencies between stages are stored in the data directory. If the user specifies any additional variable or objects to be treated as output, the serialized files will be stored in the output directory. 