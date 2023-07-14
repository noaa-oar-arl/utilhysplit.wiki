Welcome to the utilhysplit wiki!

## ashapp

###  Simple dispersion runs
* MainDispersion(MainRunInterface)
*      RunDispersion(ModelRunInterface)
*      OutputDispersion(ModelOutputInterface)
*      TODO - graphics

### Ensemble dispersion runs
*   MainEnsemble(MainDispersion)
*     EnsembleDispersion(ModelCollectionInterface)
*     OutputDispersion(ModelOutputInterface)
*     TODO - grapics

### Data insertion runs
*   MainEmitTimes(MainDispersion)
*     CollectEmitTimes(ModelCollectionInterface)
*     OutputDispersion(ModelOutputInterface)
*     TODO -graphics

### Inversion runs using source term
*    MainEmitTimes(MainDispersion)

### Inversion unit source runs
*   MainInverse(MainDispersion)
*     CollectInverse(ModelCollectionInterface)
*     OutputDispersion(ModelOutputInterface)
*     TODO - graphics

### Inversion unit source runs with GEFS
*     MainGEFSInverse(MainInverse)
*     CollectInverse(ModelCollectionInterface)
*     OutputDispersion(ModelOutputInterface)
*     TODO - graphics

### TODO
*     forward trajectory runs
*     ensemble trajectory runs
*     backward trajectory runs

