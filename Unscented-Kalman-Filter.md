## Description

The Unscented Kalman filter (UKF) is a nonlinear Bayesian filtering algorithm. Given a system model, along with measured input and output data, the UKF estimates the internal system state.

## Use

A UKF is created by specifying the system model to use, the process noise covariance matrix values, and the sensor noise covariance matrix values. Once instantiated, it must be initialized using the current time, the initial state, and the initial inputs.

Once initialized, the UKF may be used. The step function updates the state estimate of the UKF with the current time, the current system inputs, and the current measured system outputs. The current state estimate can be obtained using the getStateEstimate member function.

## Configuration

| Parameter | Description |
| --------- | ----------- |
| Observer.Q [Required] | The process noise covariance matrix for the model. These must be specified in the order that is consistent with the model. It is represented as a comma-separated list of values, going row by row. |
| Observer.R [Required] | The sensor noise covariance matrix for the model. These must be specified in the order that is consistent with the model. It is represented as a comma-separated list of values, going row by row. |