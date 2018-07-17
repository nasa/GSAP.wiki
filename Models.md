## Description
Models are utilized to represent the behavior of a component. Prognostics is commonly performed by using a model that describes both the healthy and damaged behavior of the components. The [ModelBasedPrognoser class](https://github.com/nasa/GSAP/wiki/Model-Based-Prognoser) uses the models to perform prognostics.

![](https://github.com/nasa/GSAP/blob/4890d85e85105fcd1dc8755aa8192bd604b13e4f/images/observerpredictor.png)

[comment]: # (CT: DESCRIPTION NEEDED)
So far, the GSAP Model Library consists of the Battery Model. Click on the model for more information.

* **[[Battery Model]]** 

### Adding new Models
To add new models to the system do the following:

1. Copy EmptyModel.cpp and EmptyModel.h from the templates directory and rename to the name of your model
2. Follow the instructions inside EmptyModel.cpp to create your model