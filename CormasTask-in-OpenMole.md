# The full script 

```
// OpenMole Variable definition.
// Those variables will be populated in openMole
// and send in JSON to Pharo/Cormas
val seed = Val[Int]
val numberOfFires = Val[Int]
val numberOfFiremen = Val[Int]
val percentageOfTrees = Val[Double]
val dimensionMin = Val[Int]
val dimensionMax = Val[Int]
val nbTrees = Val[Int]



val model = CORMASTask("CMFireAutomataModel simuOpenMole") set (
    //resources += workDirectory / "Cormas-Model-FireAutomata.st",
    inputs += seed,
    inputs += (numberOfFires.mapped, numberOfFiremen.mapped, percentageOfTrees.mapped, dimensionMin.mapped, dimensionMax.mapped),
    outputs += (seed, numberOfFires, numberOfFiremen, percentageOfTrees, dimensionMin, dimensionMax, nbTrees.mapped),
    numberOfFires := 3,
    numberOfFiremen := 10,
    percentageOfTrees := 0.65,
    dimensionMin := 60,
    dimensionMax := 80
)

// a sampling for numberOfFires between 1 to 10.
DirectSampling(
  evaluation = model,
  sampling = (numberOfFires in (1 to 10)) x (seed in (UniformDistribution[Int]() take 100))
) hook (workDirectory / "results_by50_sge.csv")
```
