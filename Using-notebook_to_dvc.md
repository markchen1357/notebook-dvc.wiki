### Assumptions

The key assumption that is made is that the notebook is meant to be executed in a top down order and that each code cell corresponds
to a stage in the dvc pipeline.

### Stages

Each code cell in the notebook will be transformed into a dvc stage in the dvc pipeline. For each dvc stage there will be a python module which executes the contents of the corresponding code cell. D