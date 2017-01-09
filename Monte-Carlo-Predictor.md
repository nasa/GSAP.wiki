## Description

The Monte Carlo Predictor implements a Monte Carlo sampling-based prediction algorithm. Given a system model, a specification of process noise variance values and input uncertainty values, a number of samples, and a prediction horizon, the algorithm simulates several realizations of the system model for the given inputs, and computes predicted event times and the trajectories of certain system variables during the prediction horizon. 

## Use

The Monte Carlo Predictor is configured by specifying the system model and the various algorithm parameters. Once configured, the prediction algorithm can be executed using the predict member function, given the time of prediction, and an estimate of the current system state.

## Configuration

| Parameter | Description |
| --------- | ----------- |
| Model.processNoise [Required] | This is a vector consisting of the variances of each process noise term. There exists a process noise term corresponding to every state in the model, and is assumed to follow a Gaussian distribution with zero mean and variance specified in the configuration file. |
| Predictor.inputUncertanty [Required] | A specification of the uncertainty in the input parameters specifying the future inputs to the system. For the battery model, it expects quadruples of  numbers, one for each loading segment: the mean of the load (in W), the standard deviation of the load, the mean of the segment duration (relative to the initial time) and the standard deviation of the segment duration. |

## Questions 