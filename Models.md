## Description
Models are utilized to represent the behavior of a component. Prognostics is commonly performed by using a model that describes both the healthy and damaged behavior of the components. The [ModelBasedPrognoser class](https://github.com/nasa/GSAP/wiki/Model-Based-Prognoser) uses these models to perform Prognostics.

![](https://github.com/nasa/GSAP/blob/33d3ca077f1d5057b82980c8618df9802c09d600/images/observerpredictor.png)

[comment]: # (CT: DESCRIPTION NEEDED)
So far, the GSAP Model Library consists of the Battery Model. Click on the model for more information.

* **[[Battery Model]]** 

### Adding new Models
To add new models to the system do the following:

1. Copy EmptyModel.cpp and EmptyModel.h from the templates directory and rename to the name of your model
2. Follow the instructions inside EmptyModel.cpp to create your model