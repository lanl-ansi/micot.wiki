# Run Powerworld Executable Installation

1. Download and install the [java 7](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html) or later run time environment. 

  * **Windows**
    1. The windows installation of java does not typically update PATH variable with the location of the java executable. 
    2. To enable command line execution of java, see http://docs.oracle.com/javase/7/docs/webnotes/install/windows/jdk-installation-windows.html#path

  * **Mac** 
    ```
    brew install Caskroom/cask/java
    ```
  * **Linux**
    ```
    sudo apt install java-common
    sudo apt-get install default-jre
    ```

2. Install a git command line tool

  * **Linux**
    ```
    sudo apt-get install git
    ```
3. Get the Powerworld jar file
    ```
    git clone https://github.com/lanl-ansi/micot-powerworld.jar.git
    ```
4. Follow the DOCM and Powerworld installation instructions

5. Test the executible using the examples included in the git repository checked out in step 4 (using the micot-powerworld.jar file that was checked out)
    ```
    java -jar micot-powerworld.jar -p test_data/ep/powerworld/B7OPF.RAW -m application_data/powerworld/config-powerworld-mods-only.json
    ```
6. The -p is a required field that points at the location of the power flow model.  Supported formats include RAW and powerworld binaries. -m is an optional field that points at an input json file that modifies the power flow model. Supported functions are listed in the next sections.  The output is provided in standard out as JSON format.

# JSON Input Specifications

# Supported Modification Inputs

# JSON Output Specifications