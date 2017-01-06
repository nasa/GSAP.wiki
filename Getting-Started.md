INTRO 

## Requirements
Cmake (https://cmake.org)

## Compiling
Compile using the cmake list included and the cmake tool (https://cmake.org)

## Running
Running a GSAP deployment requires an entry point. This entry point is a main function that registers any models, observers, predictors, prognosers, or communicators used with the relevant factory, and points the Prognostic Manager to the relevant prognostic configuration file.

Once the GSAP deployment is started up, a command prompt should appear. Here you can command the deployment between four modes:
* **Enabled**: This is the mode that that the system starts in. In this mode the communicators are initialized and running, and the prognosers are initialized, but not yet running. To start the prognosers use the start command.

* **Started**: In this mode both the communicators and prognosers are running. From here the prognosers can be paused with the pause command, and the system can be stopped with the stop command.

* **Paused**: At this point the communicators continue, but the prognosers have paused. From here the prognosers can be resumed with the resume command and the system can be stopped with the stop command

* **Stop**: This is the mode where everything is shut down, after execution. GSAP can be stopped using the stop command at any time.

The GSAP deployment keeps a log file (log.txt) of all operations in the same
directory as the executable.