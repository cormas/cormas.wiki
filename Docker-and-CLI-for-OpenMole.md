[OpenMole](https://openmole.org/) is used, in order to diagnoses your numerical model and optimizes its dynamics, taking advantage of distributed computing environments. The typical usages are model calibration, model exploration, machine learning, optimization, data processing. 

Using the Pharo [Command Line Handler](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiRy5eM7qvbAhVEUhQKHSLBCHIQFggqMAA&url=http%3A%2F%2Fpharobooks.gforge.inria.fr%2FPharoByExampleTwo-Eng%2Flatest%2FZeroConf.pdf&usg=AOvVaw37bCnH4oYTnE1yZNQDlHCB) we have developed a way to interact with a Cormas model through [JSON](https://www.json.org/) files.

## Use pharo in Command Line
Interact with pharo in command line is possible if you have prepared your Cormas model a little bit before using the command line.

### Cormas Methods and schedulers.
In your `example` model method you need to map variable from the JSON file. Using the `Cormas-Model-Firemen` as an example and considering an `input.json` file as : 
```
{
    "numberOfFires": 3,
	"numberOfFiremen": 20,
	"percentageOfTrees": 0.65,
	"dimensionMin": 60, 
	"dimensionMax": 80
}
```
You use `conf := CmOpenMoleExchange loadJSONFile: 'input.json'.`to read the `input.json` file. Once the conf file is red, you need to map variable from the dictionary.

```Smalltalk
aModel := self newWithProgrammableScenario
        numberOfFires: (conf at: #numberOfFires) ;
        numberOfFiremen: (conf at: #numberOfFiremen);
        percentageOfTrees: (conf at: #percentageOfTrees);
        dimensions: (conf at: #dimensionMin) -> (conf at: #dimensionMax);
        activeControl: #step:;
        initSimulation.
```
Defined END value for your model
```Smalltalk
aModel simManager
        initializeSimulation;
        finalTime: 100;
        runSimulation.
``` 
Last step ... stock output in a `output.json` file `CmOpenMoleExchange saveJSONFile: aModel data`. Once you have a nice example method, you can now interact with the command line.

The entire method is : 
```Smalltalk
example2_OM
    | conf aModel |
    conf := CmOpenMoleExchange loadJSONFile: 'input.json'.
    aModel := self newWithProgrammableScenario
        numberOfFires: (conf at: #numberOfFires) ;
        numberOfFiremen: (conf at: #numberOfFiremen);
        percentageOfTrees: (conf at: #percentageOfTrees);
        dimensions: (conf at: #dimensionMin) -> (conf at: #dimensionMax);
        activeControl: #step:;
        initSimulation.
    aModel simManager
        initializeSimulation;
        finalTime: 100;
        runSimulation.
    CmOpenMoleExchange saveJSONFile: aModel data
```
### basic command line interface

```shell
curl https://get.pharo.org | bash
./pharo Pharo.image config http://ss3.gemstone.com/ss/Cormas --install=development
./pharo --headless Pharo.image eval 'CMFireAutomataModel example2_OM'
```

## Create a pharo docker file
```
# Set the base image
FROM ubuntu:16.04
# Dockerfile author / maintainer
MAINTAINER Etienne Delay <etienne.delay@cirad.fr>

# Update software repository
# and install dependencies
run dpkg --add-architecture i386
run apt-get update && apt-get install -y curl unzip libx11-6:i386 libgl1-mesa-glx:i386 libfontconfig1:i386 libssl1.0.0:i386 libcairo2:i386

RUN mkdir cormas && cd cormas
RUN curl https://get.pharo.org | bash
RUN ./pharo Pharo.image config http://ss3.gemstone.com/ss/Cormas --install=development

```
Go in the same file as you dockerfile

```shell
cd dockerCormas/
sudo docker build -t cormas .
sudo docker run --name cormas_instance -t cormas
sudo docker run -ti --volume ./input.json cormas ./pharo Pharo.image eval 'CMFireAutomataModel simuOpenMole'

```
If you need to push an existing pharo/docker version : 
```shell
sudo docker tag cormas elcep/cormas
sudo docker push elcep/cormas`
```

## Use pharo commande line inside Docker

## TODO
* Remove ubuntu and use [Alpine](https://hub.docker.com/_/alpine/)