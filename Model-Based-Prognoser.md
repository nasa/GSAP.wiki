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
If you are using the Model-based prognoser, it has its own set of configuration
parameters that it accepts. These are detailed below

| Parameter | Description |
| --------- | ----------- |
| model [Required] | The model to be used by the modelBasedPrognoser |
| observer [Required] | The observer to be used by the modelBasedPrognoser |
| predictor [Required] | The predictor to be used by the modelBasedPrognoser |
| Model.event [Required] | The name of the event(s) to predict. |
| Predictor.numSamples [Required] | The number of samples used by a predictor. |
| Predictor.horizon [Required] | The time horizon for prediction (in seconds), which is relative to the current time. |
| Model.predictedOutputs [Required] | The names of the system variables that are to be predicted and written to the SystemTrajectoies. These must be specified in the order that is consistent with the model. |
| inputs [Required] | The names of the input variables for the model. These must be specified in the order that is consistent with the model. |
| outputs [Required] | The names of the (measured) output variables for the model, associated with the system sensors. These must be specified in the order that is consistent with the model. |