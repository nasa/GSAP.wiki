# Model-Based Prognoser

## Description

### Models

* **[https://github.com/nasa/GSAP/wiki/Battery-Model Battery Model]**

### Observers

* **[https://github.com/nasa/GSAP/wiki/Unscented-Kalman-Filter-Observer Unscented Kalman Filter Observer]**

### Predictors
* **[https://github.com/nasa/GSAP/wiki/Monte-Carlo-Predictor Monte Caro]**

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