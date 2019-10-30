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

  ![](https://github.com/jpmorganchase/sandboni-core/blob/dev/doc/visitors.png)

|        	                      |                                                                                                                                                                                                                                                                          	|
|----------------                 |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| `TestClassVisitor`  | Links init/destroy methods annotated with standard JUnit annotations to the [`CDG`](/docs/sandboni-introduction#definitions)|
| `SpringControllerClassVisitor`  |Links methods and variables annotated with Spring annotations| 
| `JavaxControllerClassVisitor`|Links methods and variables annotated with Javax annotations|
| `AffectedClassVisitor`|Simply delegates class changes to the method visitor|
| `CallerClassVisitor`| Does most of the work: traverses a byte code and relates line numbers supplied in a git change set to the class methods. Builds links between the modified method and methods/fields the modified method relies on.|
| `ImplementingClassVisitor`|Links methods in each interface inherited by a class|

---
---
### <span style="color:#f09336">How the algorithm works?</span>
Sandboni uses a static analysis of compiled JVM byte-code in order to build the [`CDG`](/docs/sandboni-introduction#definitions)

#### What is static analysis?
Static analysis, also called static code analysis, is a method of examining the code without executing the program. 
It allows us to understand the code structure and its internal and external dependencies   

![](sandboni-core.png)  