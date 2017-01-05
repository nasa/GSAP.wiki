# Monte Carlo Predictor

## Description

## Use

## Configuration

| Parameter | Description |
| --------- | ----------- |
| Model.processNoise [Required] | This is a vector consisting of the variances of each process noise term. There exists a process noise term corresponding to every state in the model, and is assumed to follow a Gaussian distribution with zero mean and variance specified in the configuration file. |
| Predictor.inputUncertanty [Required] | A specification of the uncertainty in the input parameters specifying the future inputs to the system. For the battery model, it expects quadruples of  numbers, one for each loading segment: the mean of the load (in W), the standard deviation of the load, the mean of the segment duration (relative to the initial time) and the standard deviation of the segment duration. |

## Questions 