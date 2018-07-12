This page introduces the features of GSAP to new users and provides guidance on how to use the rest of this wiki. For review of what GSAP does and its framework [click here](https://github.com/nasa/GSAP/wiki).

## Requirements
* Cmake (https://cmake.org)
* Compiler capable of building C++11 (tested with gcc 4.8.1 and Clang)
* Tested with MacOS 10.12, Red Hat Enterprise Linux

## Compiling
### Compiling GSAP Libraries
1. Use the CMakeLists file with cmake to generate a makefile or other code compilation tool.
2. Compile to create Framework and Support Libraries, along with the example and unit test executables.
### Compiling Your Application
3. Compile the Framework and Support Libraries with your main function (see examples/progMain.cpp for an example), and any additional prognosers, communicators, models, observers, or predictors. 
    * Note: The main function must register any new prognosers, communicators, models, observers, or predictors with the relevant factory, and identify the primary configuration file [see Configuring](#configuring)

If unfamiliar with running CMake [click here](https://cmake.org/runningcmake/) for help.

## Running
Running a GSAP deployment requires an entry point. This entry point is a main function that registers any models, observers, predictors, prognosers, or communicators used with the relevant factory, and points the Prognostic Manager to the relevant primary configuration file. See example/progMain.cpp.

Once the GSAP deployment is started up, you can command the deployment between four modes:
* **Enabled**: This is the mode that that the system starts in. In this mode the communicators are initialized and running, and the prognosers are initialized, but not yet running. To start the prognosers use the start command. This mode is entered using the ProgManager::enable() method.

* **Started**: In this mode both the communicators and prognosers are running. From here the prognosers can be paused with the pause command, and the system can be stopped with the stop command. This mode is entered using the ProgManager::start() method.

* **Paused**: At this point the communicators continue, but the prognosers have paused. From here the prognosers can be resumed with the resume command and the system can be stopped with the stop command. This mode is entered using the ProgManager::pause() method.

* **Stop**: This is the mode where everything is shut down, after execution. GSAP can be stopped using the stop command at any time. This mode is entered using the ProgManager::stop() method.

The GSAP deployment keeps a log file (log.txt) of all operations in the same
directory as the executable.
## Configuring
A GSAP distribution is tuned using configuration files. There are three types of configuration files: the Primary Configuration File, Prognoser Configuration Files, and Communicator Configuration Files. These are described further below.

### Primary Configuration File
This is the configuration file passed to the ProgManager. It identifies where all the other configuration files are, and specifies top-level configuration. A list of the accepted parameters can be seen below:

| Parameter  | Description |
| ---------  | ----------- |
| Prognosers | A list of the prognoser configuration files to use. A prognoser will be made for each configuration file in the list |
| Communicators | A list of the communicator configuration files to use. A communicator will be made for each configuration file in the list |
| CommManager.step_size [optional] | Wait time between iterations of the commmanager in milliseconds |

### Prognoser Configuration Files
This is for configuring prognosers. Individual prognosers can have their own
configuration parameters, which are documented with the prognoser. A list of the general
configuration parameters that would be accepted by any prognoser can be seen
below.

| Parameter | Description |
| --------- | ----------- |
| type [Required] | The type of prognoser (ex: modelBasedPrognoser) |
| name [Required] | The name of the component being prognosed (ex: battery1) |
| id [Required]   | A unique identifier for the piece of hardware being prognosed (ex: Serial Number) |
| inTags [Required] | A list of tags expected from communicators in format local_name : global_name (e.g., inTags: voltage:volts, power:pwr, temperature:temp) |
| histPath [Optional] | A path for the history files |
| resetHist [Optional] | A flag to reset the recorded history for the component. Will archive the current history file and start a new one |

Visit the specific prognoser, model, or algorithm description pages for information on additional configuration parameters.

### Communicator Configuration Files
This is for configuring communicators. Individual communicators can have their own
configuration parameters, which are documented with the communicator. A list of the general
configuration parameters that would be accepted by any communicator can be seen
below.

| Parameter | Description |
| --------- | ----------- |
| type [Required] | The type of prognoser (ex: recorder) |
