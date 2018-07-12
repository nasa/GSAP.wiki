## Description
Prognosers, the core of the GSAP system, contain the fundamental logic for performing prognostics. A new prognoser is created to support a new method for performing prognostics. Many prognostics systems follow a common model-based structure. Those systems do not require the creation of a new prognoser, only the creation of a new model that will be used by the ModelBasedPrognoser class. 

![](https://github.com/nasa/GSAP/blob/master/images/prognoserfunction.png)

The GSAP Prognoser Library is shipped with one standard prognoser that is listed below. Click on the prognoser name for more information.

* **[[Model Based Prognoser]]** This prognoser is used to conduct model-based prognostics. 

#### Adding new prognosers
This is done for Prognosers that do not follow the ModelBasedPrognoser class pattern. If you are using the ModelBasedPrognoser class pattern, you do not need to create a new Prognoser. In that case you use the ModelBasedPrognoser class and add a new Model.

If you are not using ModelBasedPrognoser class follow the following instructions to create a new Prognoser:

1. Copy EmptyPrognoser.cpp and EmptyPrognoser.h from the templates directory and rename to the name of your prognoser
2. Follow the instructions inside EmptyPrognoser.cpp to create your prognoser