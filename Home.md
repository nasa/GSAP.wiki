# <div align="center"> **Note: The wiki is currently under development. Please come back later for the completed support wiki** </div>

[The Prognoser Library](#the-prognoser-library) 
| [The Communicator Library](#the-communicator-library)
| [The Support Library](#the-support-library) 
| [The Model Library](#the-model-library)
| [The Algorithm Library](#the-algorithm-library)

## What is GSAP?
The Generic Software Architecture for Prognostics (GSAP) is a framework for
applying prognostics. It makes applying prognostics more efficient by implementing many
of the common elements across prognostic applications. The standard interface of the GSAP framework
enables adaptability of prognostic algorithms and models to systems of interest.

The GSAP framework is used through the creation of communicators, prognosers, or
models (the deployment layer). The elements of the deployment layer plugs into
the framework and use the tools of the support layer. These elements are
described further below:

* **Models**:
  Models are a method of representing the behavior of a component. A common way of performing prognostics is using a model that describes both the healthy and damaged behavior of the components. The ModelBasedPrognoser class uses the models to perform prognostics.

* **Prognosers**:
  This is the core of the GSAP system. Inside the prognosers is the core logic for performing prognostics. A new prognoser is created to support a new method for performing prognostics. Many prognostics systems follow a common model-based structure. Those systems do not require the creation of a new prognoser, only the creation of a new model that will be used by the ModelBasedPrognoser class. For more information on this see the section Extending.

* **Communicators**:
  Communicators are used to communicate data with the outside world. These
function as interfaces with various data sources and sinks. Some examples could
be a playback agent that reads from a file, a GUI for displaying prognostic
results, an automated report generator, or a client that connects into a network
messaging system. These systems can receive data which will
be used by prognosers or communicate the results with operators.


Each of these components is configured through the use of configuration files.
This allows for a GSAP deployment to be configured to a new configuration or
system without any software changes.

GSAP was created by the [NASA Ames Research Center Diagnostics and Prognostics Group](https://ti.arc.nasa.gov/tech/dash/diagnostics-and-prognostics/) 

## The Wiki
This wiki aims to provide complete documentation and examples of how to use GSAP. This wiki is still very much a work in progress. If there is a section that you feel needs work, please open an issue describing what you would like to see.

## [[Getting Started]]
Introduces the features of GSAP to new users and provides guidance on how to use the rest of this wiki.

***
## The Model Library

[comment]: # (CT: DESCRIPTION NEEDED)
So far, the GSAP Model Library consists of the Battery Model.

* **[[Battery Model]]** 

### Adding new Models
To add new models to the system do the following:

1. Copy EmptyModel.cpp and EmptyModel.h from the templates directory and rename to the name of your model
2. Follow the instructions inside EmptyModel.cpp to create your model

***
## The Prognoser Library 
The GSAP Prognoser Library is shipped with one standard prognoser that is listed below. Click on the prognoser name for more information.
* **[[Model Based Prognoser]]** This prognoser is used to conduct model-based prognostics. 

#### Adding new prognosers
This is done for Prognosers that do not follow the ModelBasedPrognoser class pattern. If you are using the ModelBasedPrognoser class pattern, you do not need to create a new Prognoser. In that case you use the ModelBasedPrognoser class and add a new Model.

If you are not using ModelBasedPrognoser class follow the following instructions to create a new Prognoser:

1. Copy EmptyPrognoser.cpp and EmptyPrognoser.h from the templates directory and rename to the name of your prognoser
2. Follow the instructions inside EmptyPrognoser.cpp to create your prognoser

***
## The Communicator Library
The GSAP Communicator Library is shipped with a few standard communicators. These are listed below. Click on the communicator name for more information.
* **[[Recorder Communicator]]** This communicator is used to record information to a comma-separated file
* **[[Playback Communicator]]** This communicator is used to playback data from a delimited file
* **[[Random Communicator]]** This communicator is used for testing. It sets the value of every sensor to a random number in a range specified by the user.

#### Adding New Communicators
To connect GSAP to your system you may need to create a new communicator. To create a new communicator do the following:

1. Copy EmptyCommunicator.cpp and EmptyCommunicator.h from the templates directory and rename to the name of your communicator
2. Follow the instructions inside EmptyCommunicator.cpp to create your communicator

***
## The Support Library
The GSAP Support Library includes a number of generic tools useful for conducting prognostics. These include:

[comment]: # (CT: We should add descriptions and separate pages for this)

* **ConfigMap** 
* **GaussianVariable**
* **Matrix**
* **ProgData**
* **Statistical Tools**
* **TCPSocket**
* **TCPServer**
* **Thread Safe Log**
* **UData**
* **UDPSocket**


***
## The Algorithm library
The following algorithms can be utilized by prognosers to perform prognostics of the system.

[comment]: # (CT: DESCRIPTION NEEDED)

* **Observers:**
   * **[[Unscented Kalman Filter | Unscented-Kalman-Filter]]**
   * **[[Particle Filter |Particle-Filter]]**
* **Predictors**
   * **[[Monte Carlo | Monte Carlo Predictor]]**
   * **Latin Hyper-Cube: COMING SOON**

### Adding new Observers
To add new observers to the system do the following:

1. Copy EmptyObserver.cpp and EmptyObserver.h from the templates directory and rename to the name of your observer
2. Follow the instructions inside EmptyObserver.cpp to create your observer

### Adding new Predictors
To add new predictors to the system do the following:

1. Copy EmptyPredictor.cpp and EmptyPredictor.h from the templates directory and rename to the name of your predictor
2. Follow the instructions inside EmptyObserver.cpp to create your predictor