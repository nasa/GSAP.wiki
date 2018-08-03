## Description
Model Based Prognosers utilize Observer and Predictor algorithms to perform Prognostics of the system.

![](https://github.com/nasa/GSAP/blob/33d3ca077f1d5057b82980c8618df9802c09d600/images/observerpredictor.png)

[comment]: # (CT: DESCRIPTION NEEDED)

## Observers
* **[[Unscented Kalman Filter | Unscented-Kalman-Filter]]**
   * **[[Particle Filter |Particle-Filter]]**

### Adding new Observers
To add new observers to the system do the following:

1. Copy EmptyObserver.cpp and EmptyObserver.h from the templates directory and rename to the name of your observer
2. Follow the instructions inside EmptyObserver.cpp to create your observer


## Predictors
* **[[Monte Carlo | Monte Carlo Predictor]]**

### Adding new Predictors
To add new predictors to the system do the following:

1. Copy EmptyPredictor.cpp and EmptyPredictor.h from the templates directory and rename to the name of your predictor
2. Follow the instructions inside EmptyPredictor.cpp to create your predictor



* **Observers:**
   * **[[Unscented Kalman Filter | Unscented-Kalman-Filter]]**
   * **[[Particle Filter |Particle-Filter]]**
* **Predictors**
   * **[[Monte Carlo | Monte Carlo Predictor]]**

### Adding new Observers
To add new observers to the system do the following:

1. Copy EmptyObserver.cpp and EmptyObserver.h from the templates directory and rename to the name of your observer
2. Follow the instructions inside EmptyObserver.cpp to create your observer

### Adding new Predictors
To add new predictors to the system do the following:

1. Copy EmptyPredictor.cpp and EmptyPredictor.h from the templates directory and rename to the name of your predictor
2. Follow the instructions inside EmptyPredictor.cpp to create your predictor