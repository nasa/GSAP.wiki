## Description

The model-based prognoser implements the model-based prognostics paradigm. In model-based prognostics, a model of the system is used for both state estimation and prediction. The paradigm is general, in that given the system model, any appropriate state estimation algorithm (observer) and prediction algorithm can be used. In using a model-based prognoser, the user selects the model to use, the observer to use, and the predictor to use, along with configuration parameters specific to the selected model and algorithms.

For more details on this approach to prognostics, see the following paper:

* [Model-based Prognostics with Concurrent Damage Progression Processes](http://matthewjdaigle.com/pubs/DaigleEtAl-PrognosticsConcurrentDamage-SMC.pdf)

### Models
The following model is included with the GSAP framework.

* **[Battery](https://github.com/nasa/GSAP/wiki/Battery-Model)**

### Adding new Models
To add new models to the system do the following:

1. Copy EmptyModel.cpp and EmptyModel.h from the templates directory and rename to the name of your model
2. Follow the instructions inside EmptyModel.cpp to create your model

### Observers
The following Observer is included with the Prognostics Support Library:
* **[Unscented Kalman Filter](https://github.com/nasa/GSAP/wiki/Unscented-Kalman-Filter-Observer)**

### Adding new Observers
To add new observers to the system do the following:

1. Copy EmptyObserver.cpp and EmptyObserver.h from the templates directory and rename to the name of your observer
2. Follow the instructions inside EmptyObserver.cpp to create your observer

### Predictors
The following Predictor is included with the Prognostics Support Library:
* **[Monte Carlo](https://github.com/nasa/GSAP/wiki/Monte-Carlo-Predictor)**

### Adding new Predictors
To add new observers to the system do the following:

1. Copy EmptyPredictor.cpp and EmptyPredictor.h from the templates directory and rename to the name of your predictor
2. Follow the instructions inside EmptyObserver.cpp to create your predictor

## Use

## Configuration
The configuration parameters for the model-based prognoser are described below:


| Parameter | Description |
| --------- | ----------- |
| type [Required] | The type of prognoser (ex: modelBasedPrognoser) |
| name [Required] | The name of the component being prognosed (ex: battery1) |
| id [Required]   | A unique identifier for the piece of hardware being prognosed (ex: Serial Number) |
| inTags [Required] | A list of tags expected from communicators in format local_name : global_name (e.g., inTags: voltage:volts, power:pwr, temperature:temp) |
| model [Required] | The model to be used by the modelBasedPrognoser |
| observer [Required] | The observer to be used by the modelBasedPrognoser |
| predictor [Required] | The predictor to be used by the modelBasedPrognoser |
| histPath [Optional] | A path for the history files |
| intervalDelay [Optional] | Delay (in milliseconds) between iteration of the prognoser loop |
| resetHist [Optional] | A flag to reset the recorded history for the component. Will archive the current history file and start a new one |