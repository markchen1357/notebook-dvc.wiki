## Assumptions

The key assumptions that are made is that the notebook is meant to be executed in a top down order and that each code cell corresponds
to a stage in the dvc pipeline.

Each code cell is transformed into a dvc stage in the dvc pipeline. For each dvc stage there is a python file which executes the
contents of the corresponding code cell. Dataflow is analyzed through def-use analysis in the original notebook, by analyzing the 
def=use pairs between cells in the notebook. Note that all dataflow analysis is done through the assumption of top down execution. 
Then the def-use information is used to tell which variables flow between the stages and thus need to be stored and loaded.
Variables defined in a stage that are later on used are pickled and then stored and variables in a stage that are used are loaded
in by passing the pickled file as a command line argument. 