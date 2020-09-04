# Setup
The following explains which software is required for the Gradoop tutorial.

## Java 

For the Gradoop-Tutorial java 8 is required.
Install Java 8 (Unix). For Windows installation see [here](https://www.java.com/en/download/help/windows_manual_download.xml).
```
sudo apt install openjdk-8-jdk
```

Check Java Version:
```
java -version
```

The output should be something like:
```
openjdk version "1.8.0_265"
```

If multiple Java versions are installed just change the java default (Unix):
```
sudo update-alternatives --config java
```

The output of this command looks like this:

```
There are 2 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                      Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-11-oracle/bin/java     1062      auto mode
* 1            /usr/lib/jvm/java-8-openjdk/jre/bin/java   1061      manual mode
  2            /usr/lib/jvm/java-8-oracle/bin/java     1062      manual mode

Press enter to keep the current choice[*], or type selection number:
```
## Maven

Installation of maven 3 (Unix). For Windows installation see [here](https://docs.wso2.com/display/IS323/Installing+Apache+Maven+on+Windows).
```
sudo apt install maven
```
Check maven version:
```
mvn -version 
```
Output should look like this: 
```
Apache Maven 3.6.3
Maven home: /usr/share/maven
Java version: 1.8.0_265, vendor: Private Build, runtime: /usr/lib/jvm/java-8-openjdk-amd64/jre

```
## Graphviz
To visualize the results of our task, we use the .dot format that is supported by [Graphviz](https://graphviz.gitlab.io/download/).

We prefer to install the tool. 

```
sudo apt install graphviz
```

An alternative is the Online GraphViz tool [here](https://dreampuf.github.io/GraphvizOnline/#digraph%20%7B%0A%0Asubgraph%20cluster_g5f510d30ea80a38fa8609449%7B%0Alabel%3D%22Gradoop%20Tutorial%22%3B%0Av5f510d30ea80a38fa86094465f510d30ea80a38fa8609449%20%5Bshape%3DMrecord%2C%20label%3D%22Hello%22%5D%3B%0Av5f510d30ea80a38fa86094475f510d30ea80a38fa8609449%20%5Bshape%3DMrecord%2C%20label%3D%22World%22%5D%3B%0Av5f510d30ea80a38fa86094465f510d30ea80a38fa8609449-%3Ev5f510d30ea80a38fa86094475f510d30ea80a38fa8609449%20%5Blabel%3D%225f510d30ea80a38fa8609448%22%5D%3B%0A%7D%0A%0A%7D) where you can paste the content of our generated dot files.

## Test Execution
First clone the git [gradoop-tutorial](https://github.com/dbs-leipzig/gradoop-tutorial) repository.
```
git clone https://github.com/dbs-leipzig/gradoop-tutorial.git
```
Execute our Hello World example class.
```
mvn exec:java -Dexec.mainClass="org.gradoop.tutorial.HelloWorld" -Dexec.cleanupDaemonThreads=false
```