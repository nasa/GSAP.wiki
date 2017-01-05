## What is GSAP?
The Generic Software Architecture for Prognostics (GSAP) is a framework for
applying prognostics. It makes applying prognostics easier by implementing many
of the common elements across prognostic applications. The standard interface
enables reuse of prognostic algorithms and models across systems using the GSAP
framework.

The GSAP framework is used through the creation of communicators, prognosers, or
models (the deployment layer). The elements of the deployment layer plugs into
the framework and use the tools of the support layer. These elements are
described further below:

* **Communicators**:
  Communicators are used to communicate data with the outside world. These
function as interfaces with various data sources and sinks. Some examples could
be a playback agent that reads from a file, a GUI for displaying prognostic
results, an automated report generator, or a client that connects into a network
messaging system (for example: SCADA). These systems can receive data which will
be used by prognosers or communicate the results with operators.

* **Prognosers**:
  This is the core of the GSAP system. Inside the prognosers is the core logic for performing prognostics. A new prognoser is created to support a new method for performing prognostics. Many prognostics systems follow a common model-based structure. Those systems do not require the creation of a new prognoser, only the creation of a new model that will be used by the modelBasedPrognoser. For more information on this see the section Extending.

* **Models**:
  Models are a method of representing the behavior of a component. A common way of performing prognostics is using a model that describes both the healthy and damaged behavior of the components. The modelBasedPrognoser uses the models to perform prognostics.

Each of these components is configured through the use of configuration files.
This allows for a GSAP deployment to be configured to a new configuration or
system without any software changes.

## The Wiki
This wiki aims to provide complete documentation and examples of how to use GSAP. This wiki is still very much a work in progress. If there is a section that you feel needs work, please open an issue describing what you would like to see.

## Table of Contents
### [[Getting Started]]
Introduces the features of GSAP to new users and provides guidance on how to use the rest of this wiki.

### Communicators
DESCRIPTION

#### Adding New Communicators
1. Copy EmptyCommunicator.cpp and EmptyCommunicator.h and rename to the name of your communicator
2. Follow the instructions inside EmptyCommunicator.cpp to create your communicator

#### Included Communicators
* **[[Recorder Communicator]]**
* **[[Playback Communicator]]**
* **[[Random Communicator]]**

### Prognosers
DESCRIPTION

#### Adding new prognosers
This is done for Prognosers that do not follow the modelBasedPrognoser pattern. If you are using the modelBasedPrognoser pattern, you do not need to create a new Prognoser. In that case you use the modelBasedPrognoser and add a new Model.

If you are not using modelBasedPrognoser follow the following instructions to create a new Prognoser:

1. Copy EmptyPrognoser.cpp and EmptyPrognoser.h and rename to the name of your prognoser
2. Follow the instructions inside EmptyPrognoser.cpp to create your prognoser

#### Included Prognosers
* **[[Model Based Prognoser]]**