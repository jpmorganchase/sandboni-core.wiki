Sandboni consists of a few parts: 
  1. The SCM inspector that identifies changes between two SCM revisions or a revision and the "yet to be committed" code.    
  1. The engine that builds a [`Change Dependency Graph (CDG)`](/docs/sandboni-introduction#definitions) for the change set supplied by the Git inspector.  
  1. A series of plugins: Maven, Gradle, IntelliJ, Jules Global Library (JGL).  
 
### <span style="color:#f09336">The Engine</span>
The Engine implements the first Sandboni design principle - [`Principle of Least Effort`](/docs/sandboni-introduction#design-principles)- by applying the static 
JVM byte code analysis without actually executing it. This is an exceptionally efficient way to 
build a [`CDG`](/docs/sandboni-introduction#definitions)  and detect [`change`](/docs/sandboni-introduction#definitions)-related tests. 
Consequently, for a low penalty in time and compute resources, we can execute the Sandboni filter just-in-time and every 
time we derive a [`change code coverage`](/docs/sandboni-introduction#definitions). The stateless engine does not need 
persistent stores, in-memory caches, and extensive synchronizations. This makes our task much easer and we can fully focus on the algorithm's complexities.

 ![](img/the-core.png)
                                                                                                                                                                                                                                                                	|
|----------------                 |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| `Processor`                        |Placed at the heart of the engine, its the coordinator between the other parts - every interaction between other components happens through the Processor.|
| `Context`                      |Shared information about the [`CDG`](/docs/sandboni-introduction#definitions)| 
| `GitInterface`                   |The client API to the SCM inspector that we'll cover shortly. Supplies a change set details: what files were changed, change type - add, delete, rename/move, and line numbers | 
| `Finder` |Finders build [`CDG`](/docs/sandboni-introduction#definitions). A Finder reads byte code or source files and creates incoming and outgoing links between nodes. For byte code files (i.e. *.class), nodes are interfaces, abstract classes, and their implementations, methods, and instance and class variables. Nodes constructed from source files are Cucumber feature and scenario names or HTTP URLs from Selenium tests.|
| `Connector`                   |After Finders are done, Connectors enrich the [`CDG`](/docs/sandboni-introduction#definitions). Most of them create links between the main code and non-JUnit tests that byte code inspection could not identify. Some of them enrich the nodes with commit-level information.| 
| `Builder`         | The keeper of [`CDG`](/docs/sandboni-introduction#definitions) - constructs the graph and coordinates all graph's operations|

---
---
### <span style="color:#f09336">How the algorithm works?</span>
Sandboni uses a static analysis of compiled JVM byte-code in order to build the [`CDG`](/docs/sandboni-introduction#definitions)

#### What is static analysis?
Static analysis, also called static code analysis, is a method of examining the code without executing the program. 
It allows us to understand the code structure and its internal and external dependencies   

![](sandboni-core.png)  