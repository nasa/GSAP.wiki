# NOTE: THIS PAGE IS STILL UNDER CONSTRUCTION

# Development Focuses
1. **Usability**: GSAP should be very easy to use. MORE
2. **Compatibility**: GSAP should be compatible across many OSs (Windows, Mac,
   Linux)
3. **Consistency**: GSAP should be as consistent as possible with standards, naming schemes, etc.
4. **Extendability**: GSAP should be designed to be modular, supporting the extension to include additional tools, configurations, and features
5. **Scalability**: GSAP should be designed to be scalable, capable of running with many prognosers and communicators, and large amounts of data.

## Components
GSAP itself consists of the framework 

### Framework
The framework contains the core functionality for running GSAP, including the logic used to run initiate and run prognostics. There are also a few prognosers and communicators that are distributed with GSAP, these are considered part of the Framework.

### Support
The support library contains the discrete functions to support prognosers, communicators, and the framework. This includes things such as the logger, statistics tools, filters, configuration management tools, etc.

# Logging 
ThreadSafeLog contains a singleton class for logging messages for debugging. This should be used heavily throughout GSAP. Create a regference to the singleton logger object using the following line:
     Log & logger = Log::Instance();

To use the log you can then use the WriteLine and FormatLine functions. These functions take the logging level (described below), the tag (Some identifier for that piece of code: Could be a class name), and the message. For example
    logger.WriteLine(LOG_FATAL, "ClassName", "Error Description");
    logger.FormatLine(LOG_WARNING, "ClassName", "Key %s not recognized. Did you mean %s? Ignoring key", key, otherKey);
    logger.LogVerbatim("Some text");

The first argument is the level of the log. Choose from the following list:
    //     OFF: No logging at all will be performed.
    //   FATAL: Critical errors that would normally result in termination of the program.
    //   ERROR: All errors not covered by FATAL
    //    WARN: Potentially, but not definitely, incorrect behavior
    //    INFO: Information about normal actions taken by the plugin.
    //   DEBUG: More verbose information usefull for debugging.
    //   TRACE: Log all the things!

The verbosity can be set anywhere using logger.setVerbosity(). All messages of that severity or above will then be written to the log. For example. If you have the following lines:

   logger.WriteLine(LOG_TRACE, "Example", "Trace");
   logger.WriteLine(LOG_WARN, "Example", "WARNING!");

If verbosity is set to INFO, only the second line will be written. If verbosity is set to ERROR, nothing will be written. Finally, if verbosity is set to TRACE, both lines will be written.

NOTE: DO NOT USE setVerbosity inside any Framework or Support files. This should only be done by the end user in their main file.

# Troubleshooting
