# Resilient Design Executable Installation

1. Download and install the [java 7](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html) or later run time environment. RDT is designed to be compatible with java 7.0.0.0 and later.  It has been tested under the following java versions.

| | Windows 7                | Windows 10                 | Debian Weeezy                          | Ubuntu 16.04.1 |
|:---------------| :-------------------------:|:--------------------------:|:--------------------------------------:|:---------------------------------:|
JAVA version | oracle build 1.8.0_121-b13 | oracle build 1.8.0_121-b13 | openJDK build 1.7.0_111-2.6.7-2~deb8u1 | OpenJDK version 1.8.0_121|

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
3. Install cplex, SCIP, and/or Coin-or (see the [README](https://github.com/lanl-ansi/micot))

4. Get the RDT jar file
    ```
    git clone https://github.com/lanl-ansi/micot-application-rdt.git
    ```
5. Test RDT using the examples included in the git repository checked out in step 4 (using the micot-rdt.jar file that was checked out)
    ```
    java -jar micot-rdt.jar -c lpnorm/example.json -e out.json
    ```

# JSON Input Format

# JSON Output Format
