# Introduction

### What is Model-based Testing?
Model-based testing is a _grey-box testing approach_ that provides coverage _based on a model_ (a limited-knowledge representation) of the system-under-test. In this course (and for the purpose of this tutorial), we will use _a state model (statechart)_ of the system-under-test for model-based testing purposes.

### What is GraphWalker?
[GraphWalker](https://graphwalker.github.io/) is an open-source model-based testing tool. Users would use GraphWalker:
1. to create a statechart that they would like to test (in our case, using the GraphWalker Studio editor).
2. to generate paths through the statechart according to specified algorithms and end conditions.
3. to verify the correctness of the statechart implementation.

GraphWalker also offers a Maven plug-in for integration into Java Projects.

### What does this tutorial contain?
In this tutorial, we are given a system specification written in natural language. We will:
1. Create a corresponding statechart using GraphWalker.
2. Integrate the statechart into a Maven project. This will involve mapping the statechart components to Java.
3. Run tests on the Maven project using GraphWalker.

# Using GraphWalker Studio
This section contains instructions on how to use GraphWalker Studio to create a statechart for the system-under-test (SUT) described below.

### 0. System Specification


> The system-under-test (SUT) is a car door. It is initially in a _closed_ state. A user may _open_ the door, which brings it to an _opened_ state. A user may _close_ an open door, which brings it back to a _closed_ state. A user may _lock_ a closed door to make it a _locked_ door. A locked door may be _unlocked_ by the user, which would bring it back to a _closed_ state.


### 1. Install GraphWalker Studio

1. Download the `graphwalker-studio-4.3.1.jar` file located on the [GraphWalker GitHub page](https://github.com/GraphWalker/graphwalker-project/releases/tag/4.3.1).
2. Run the `.jar` file using the following command:
```
java -jar graphwalker-studio-4.3.1.jar
```
3. Navigate to [http://localhost:9090/studio.html](http://localhost:9090/studio.html) to access the GraphWalker Studio.

### 2. Create a model for the SUT in GraphWalker Studio

1. __Creating an empty model__: Click on the ![](https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Tutorial8/plus.png) button at the top left to create an empty model. This opens the __editor view__.
2. __Creating a vertex__: In the _editor view_ area, while holding the keyboard key _v_, click the left mouse button.
3. __Creating an edge__: In the _editor view_ area, while holding the keyboard key _e_,
    * click and hold the left mouse button on the source vertex.
    * drag the mouse cursor to the target vertex and release the left mouse button
4. __Adjusting the element names__: In the _editor view_ area,
    * select the element you wish to rename.
    * open the _side bar_ by clicking on the ![](https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Tutorial8/options.png) button.
    * rename the element.
5. __Selecting the start element__: In the _editor view_ area,
    * select the start element.
    * open the _side bar_ by clicking on the ![](https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Tutorial8/options.png) button.
    * toggle the _Start element_ switch.

__NOTE:__ You may rename your model to something more relevant, like _CarDoorModel_.

__SAMPLE SOLUTION:__ A picture of a sample solution for the System Specification described above is located [here](https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Tutorial8/solution-model.png).

### 3. Test your statechart. 

To do so, click on the ![](https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/34638c4ea7d6a5efc9dcf0565a94bdd899cd68e7/figs/Tutorial8/play.png) _play_ button located at the left side of your window. This will start an animation that shows that GraphWalker is traversing your statechart.

### 4. Export a `.json` file for your statechart. 

Once your statechart is completed, you should export a corresonding `.json` file by clicking on the ![](https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/34638c4ea7d6a5efc9dcf0565a94bdd899cd68e7/figs/Tutorial8/save.png) _save_ icon at the left of your window.

# Integrating GraphWalker into your Maven Project

### 1. Clone the template GraphWalker project

To start your implementation, you should clone the template graphWalker project located [here](https://github.com/McGill-ECSE429-Fall2021/carDoor-graphwalker-template). This repository contains two directories. The `com.company.carDoor/` folder contains the java implementation of the system specified in the previous section. The `com.company.graphwalker/` folder contains a template repository where we will integrate the GraphWalker implementations.

After cloning the repository, run the following commands to ensure that all the dependencies are installed properly:

```
cd carDoor-graphwalker-template
mvn install
```

__NOTE:__ Optionally, you may start a new GraphWalker Maven project from scratch (instead of using the template provided in the `com.company.graphwalker/` directory) by running the command below.
```
mvn archetype:generate -B \
-DarchetypeGroupId=org.graphwalker \
-DarchetypeArtifactId=graphwalker-maven-archetype \
-DgroupId=com.company -DartifactId=myProject \
-DarchetypeVersion=LATEST
```

### 2. Add the generated `.json` file to the project

As a first step, you should add the `.json` file you generated by GitHub Studio into the `com.company.graphwalker/src/main/resources/com/company/` directory. You should delete the exisiting `insertJsonStatechartHere.txt` file as it is just a placeholder.

### 3. Generate a Java interface from your `.json` file

We are now ready to start working with GraphWalker. While in the repository source folder, run the following commands to generate Java source code from your `.json` file:

```
cd com.company.graphwalker
mvn graphwalker:generate-sources
```

This will generate a Java interface in the `target/generated-sources/graphwalker/com/company/` folder. The Java interface should look like the code snippet below (it should contain all the vertices and edges you included in your GraphWalker Studio Statechart).

```
// Generated by GraphWalker (http://www.graphwalker.org)
package com.company;

import org.graphwalker.java.annotation.Model;
import org.graphwalker.java.annotation.Vertex;
import org.graphwalker.java.annotation.Edge;

@Model(file = "com/company/CarDoorModel.json")
public interface CarDoorModel {

    @Vertex()
    void v_Closed();

    @Edge()
    void e_unlock();

    @Vertex()
    void v_Opened();

    @Edge()
    void e_lock();

    @Vertex()
    void v_Locked();

    @Edge()
    void e_close();

    @Edge()
    void e_open();
}
```

### 4. Create an implementing class for the generated interface

Now that you have generated the Java interface, you must create an implementing class to be able to run GraphWalker tests.
This implementing class will act as a mapping between GraphWalker and the SUT implementation provided in the `com.company.carDoor` directory.

A partially written implementing class is provided in the `com.company.graphwalker/src/main/java/com/company/CarDoortest.java` file. You must complete the file by adding the missing implementations for the abstract methods included in the generated Java interface. You may also need to modify some of the class and method names provided in the partial file such that they correspond to the naming you have used in your GraphWalker Studio model.

When writing the implementing class, it is important to keep in mind the semantics of edges and vertices:
* Edges represent _operations_ performed on the system. Therefore, an edge definition should contain a function call to the corresponding SUT function.
* Vertices represent _states_ of the statechart. When the traversal reaches a vertex, we should make assertions to check whether the SUT is behaving as explained in the specification.

With that having been said, the final implementation of the generated Java interface should look like the code snippet bellow. Note that each edge method (with a name that starts with "e_") contains a single function call, while each vertex method (with a name that starts with "v_") contains an assertion that checks the current state. __Important:__ A vertex method may also contain other assertions that pertain to other information about the SUT, if such information is provided in the System Specification.

```
package com.company;

import org.graphwalker.core.machine.ExecutionContext;
import org.graphwalker.java.annotation.GraphWalker;
import org.junit.Assert;

@GraphWalker(value = "random(edge_coverage(100))", start = "v_Closed" )
public class CarDoorTest extends ExecutionContext implements CarDoorModel {

    private final CarDoor door = new CarDoor();
    
    @Override
    public void e_unlock(){
        System.out.println("e_unlock");
        door.unlockDoor();
    }

    @Override
    public void e_lock(){
        System.out.println("e_unlock");
        door.lockDoor();
    }

    @Override
    public void e_close(){
        System.out.println("e_unlock");
        door.closeDoor();
    }

    @Override
    public void e_open(){
        System.out.println("e_unlock");
        door.openDoor();
    }

    @Override
    public void v_Closed(){
        Assert.assertTrue(door.getStatus() == CarDoorStatus.CLOSED);
        System.out.println("v_Closed");
    }

    @Override
    public void v_Opened(){
        Assert.assertTrue(door.getStatus() == CarDoorStatus.OPENED);
        System.out.println("v_Opened");
    }

    @Override
    public void v_Locked(){
        Assert.assertTrue(door.getStatus() == CarDoorStatus.LOCKED);
        System.out.println("v_Locked");
    }
}
```

# Running tests using GraphWalker

### 1. Run GraphWalker directly

After creating the implementing class for the generated Java interface, the simplest way to run GraphWalker tests is to do so directly through Maven. This can be done by running the following command while in the `com.company.carDoor` directory:

```
mvn graphwalker:test
```

This will ask GraphWalker to traverse your statechart according to a _generator_ strategy until the _stop condition_ is reached. These parameters, as well as the start vertex, are defined in the `@GraphWalker(value = "random(edge_coverage(100))", start = "v_Closed" )` annotation included in the class you implemented earlier.

For this specific example, GraphWalker will use _random edge selection_ as a generator strategy for statechart traversal, and will end the traversal once it reaches _100% edge coverage_. An extensive list of _generators_ and _stop conditions_ is provided in the [GraphWalker Documentation](https://github.com/GraphWalker/graphwalker-project/wiki/Generators-and-stop-conditions).

#### Outputs:

Running the above command will output two things:
1. A trace of the statechart traversal, in the following format:
```
e_unlock
02:58:43.679 [main] DEBUG org.graphwalker.core.machine.SimpleMachine - Context: com.company.CarDoorTest@725a790e
02:58:43.679 [main] DEBUG org.graphwalker.core.machine.ExecutionContext - Execute method: 'v_Closed' in model: 'CarDoorModel'
v_Closed
02:58:43.681 [main] DEBUG org.graphwalker.core.machine.SimpleMachine - Context: com.company.CarDoorTest@725a790e
02:58:43.681 [main] DEBUG org.graphwalker.core.machine.ExecutionContext - Execute method: 'e_open' in model: 'CarDoorModel'
e_unlock
02:58:43.682 [main] DEBUG org.graphwalker.core.machine.SimpleMachine - Context: com.company.CarDoorTest@725a790e
02:58:43.683 [main] DEBUG org.graphwalker.core.machine.ExecutionContext - Execute method: 'v_Opened' in model: 'CarDoorModel'
v_Opened
02:58:43.684 [main] DEBUG org.graphwalker.core.machine.SimpleMachine - Context: com.company.CarDoorTest@725a790e
02:58:43.684 [main] DEBUG org.graphwalker.core.machine.ExecutionContext - Execute method: 'e_close' in model: 'CarDoorModel'
e_unlock
02:58:43.686 [main] DEBUG org.graphwalker.core.machine.SimpleMachine - Context: com.company.CarDoorTest@725a790e
02:58:43.686 [main] DEBUG org.graphwalker.core.machine.ExecutionContext - Execute method: 'v_Closed' in model: 'CarDoorModel'
```
2. Some statistics of the graphWalker run:
```
Result :
{
  "totalFailedNumberOfModels": 0,
  "totalNotExecutedNumberOfModels": 0,
  "totalNumberOfUnvisitedVertices": 0,
  "verticesNotVisited": [],
  ...
}
```
### 2. Running GraphWalker programatically from a main method

Another way to run GraphWalker is through a main method. Such a method is already provided in the `com.company.graphwalker/src/main/java/com/company/Runner.java` file. To run GraphWalker though a main method, you can run the following command while in the `com.company.carDoor` directory:

```
mvn compile exec:java -Dexec.mainClass="com.company.Runner"
```

From the perspective of GraphWalker, both approaches indicated above do the same thing. However, the programatic approach allows for more customizeability and control in what exactly you want to run and what kind of data you want to output. For example, if you want to run Graphwalker on multiple different statecharts, you can simply add the corresponding classes to the `TestExecutor` object located in the `Runner.java` file.

# Sample Solution

A fully implemented sample solution for this tutorial is located [here](https://github.com/McGill-ECSE429-Fall2021/carDoor-graphwalker-template/tree/sample-solution).