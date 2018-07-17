## Description

The Particle filter (PF) is a Bayesian filtering algorithm for nonlinear dynamic systems. Given a system model, along with measured input and output data, the PF estimates the internal system state.

The Particle filter algorithm involves importance sampling in which a set of particles, each with corresponding weights, are selected. As the discrete time step increases, degeneracy is a problem that occurs in which fewer number of particles with significant weights begin to dominate other particles with smaller weights. This can be resolved by resampling a new set of N particles.

## Use

A PF is created by specifying the system model to use, process noise variance vector values, sensor noise variance vector values, and the number of particles. Once instantiated, it must be initialized using the current time, the initial state, and the initial inputs.

Some helpful functions are the step function and getStateEstimate member function. The step function updates the state estimate of the PF with the current time, the current system inputs, and the current measured system outputs. The getStateEstimate member function delivers the current state estimate.

## Configuration

| Parameter | Description |
| --------- | ----------- |
| Observer.processNoise [Required] | The process noise variance vector for the model. These must be specified in the order that is consistent with the model. It is represented as a comma-separated list of values. |
| Observer.sensorNoise [Required] | The sensor noise variance vector for the model. These must be specified in the order that is consistent with the model. It is represented as a comma-separated list of values. |
| Observer.N [Required] | The number of particles to use. |
| Observer.MinNEffective [Optional] | The minimum number of effective particles to allow before resampling. By default, this is set to one third of N. Resampling is performed to correct for particle degeneracy. |