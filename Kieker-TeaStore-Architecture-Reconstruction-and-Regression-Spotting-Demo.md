This tutorial defines how to reproduce the Kieker demo for the TeaStore that was presented for the Chemnitzer Linuxtage (https://chemnitzer.linux-tage.de/2023/de/programm/beitrag/217/). It shows how the architecture can be reconstructed and how a regression can be spotted (all locally).

# Prerequisites
Please make sure you install the following tools:
- Make sure you got JDK 11 installed and `$JAVA_HOME` set correctly.
- Make sure you got JMeter installed and `$JMETER_HOME` pointing to its folder.
- Make sure you got Kieker (https://github.com/kieker-monitoring/kieker) downloaded (e.g. `git clone https://github.com/kieker-monitoring/kieker.git`) and built via `./gradlew assemble -x test -x check -x apidoc` (we use the current 2.0.0-SNAPSHOT - please file an issue if you have a problem with this steps in a newer version). Set `$KIEKER_HOME` to the root folder of your built Kieker.
- Our Kieker-maintained fork of the TeaStore: https://github.com/kieker-monitoring/TeaStore (`git clone https://github.com/kieker-monitoring/TeaStore`)
- GraphViz (For Ubuntu: `sudo apt install graphviz`)
- docker (For Ubuntu: `sudo apt install docker.io`)

# Architecture Reconstruction

To reconstruct the architecture, we first execute the TeaStore with Kieker instrumentation. Therefore, execute the following steps:
- Get your IP (in the following lines: `$IP`)
- Checkout `kieker-debug` in the TeaStore.
- Start the TeaStore server that is already instrumented: `./startContainers.sh $IP`
- This will start some docker containers, that in theory could also be deployed in a distributed manner (and obviously require `docker` rights). It will take some time.
- After this is finished, start the execution using `./startJmeter.sh`. This will require `sudo` rights (since you need to `chown` files written by the containers).
- Analyze the results by calling `./analyze.sh`

Afterwards, you'll have the following result files:
- The deployment graph `deploymentComponentDependencyGraph.dot.png`
- The operation dependency `deploymentOperationDependencyGraph.dot.png`
These files (and the other files you can potentially create) reflect your architecture, i.e. your classes, their call hierachies and the call trees.

Additionally, you'll see some concrete execution times, e.g., for the method `AuthCartRest.addProductToCart` the execution time is typicall 1ms on average.

# Spotting Regression 1

To reproduce the first regression, please execute the following commands:
- Checkout the regression in the TeaStore repo by `git checkout regression1`.
- Start the execution as before, i.e. in short by `./startContainers.sh $IP && sleep 30 && ./startJmeter.sh && ./analyze.sh`

This will yield the same resulting files, but you'll see that due to a busy wait, the method `AuthCartRest.addProductToCart` will have an increased duration, e.g., 6ms on average (for real-world use cases, you'd need to check the difference using a statistical test, e.g., using t-test and comparing means and standard deviation).
