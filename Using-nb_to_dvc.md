### Assumptions

The key assumption that is made is that the notebook is meant to be executed in a top down order and that each code cell corresponds
to a stage in the dvc pipeline.

### Stages

The tool will transform each code cell in the notebook to a stage in the dvc pipeline. Every code cell in the notebook must have a markdown cell directly above it specifying the name of the stage it will be transformed to except for the very first code cell in the notebook where the markdown cell is optional. If the markdown cell is not given for the first code cell, it be treated as an import cell where all the import statements are extracted but any other code in the cell will note be included in the dvc pipeline. The format for providing the stage name in the markdown cell by only writing the stage name in italics on the first line like this ```**stagename**```. If any code cell (except for the first one) does not have a markdown cell specifying the stage name an exception will occur.


### Contents

Contents of the code cells must be such that the notebook is meant to be executed in top down fashion. Magic functions can be handled by the tool but are discouraged. The usage of ```from _ import *``` is also discouraged.

### Dependencies

Ensure you have dvc installed as well as node.

### Example

First clone the repository. Then switch to the directory where you want to create the dvc project. 

Run ```python {your_path}/nb_dvc/nb_to_dvc.py {your_notebook}.ipynb``` 

This will generate a directory called ```code``` which contains all the python stage code. A bash script for running the dvc commands to create the pipeline will also be generated called ```script.sh``` . Make sure you have a dvc repository initialized then run the script.  