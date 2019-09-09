## Architecture

### Design Principles
* __Principle of Least Effort__  - Do the least amount of work to detect all change-related tests and coverage. This rule applies to the required amount of computational resources, execution time, design complexity, and functionality.
* __Precautionary principle__ - When the system is unable to clearly identify a test as unrelated to the change, the system assumes that the test is related.
* __Principle of Frictionless Integration__ - Design the system as a feature set that adds an ability to perform change-centric testing to the existing IDEs, build tools, SCM systems, and CI pipelines.
* __Convention over configuration__ - Minimize the number of decisions a developer is required to make without losing the flexibility. 
(This typically means that the system should rely on sensible defaults as much as possible, but offer a manual override for every default setting.)

### Algorithm 
![sandboni block diagram](https://github.com/jpmorganchase/sandboni-core/blob/master/doc/block-diagram.png)

The above diagram is a high-level overview of the Sandboni architecture

1. Get change scope, i.e., the files and line numbers that were changed in the specified SCM range.
2. Analyze bytecode of project to find all relations inside the code
3. Build a Change Dependency Graph (CDG) based on change scope and bytecode analysis
4. Find related and disconnected tests by traversing through the CDG
5. Execute them

## Analyzing parts

1. The SCM identifies change scope between two revisions
2. The engine analyzes bytecode and builds a CDG
3. Processor finds related, disconnected tests by CDG

### SCM
Sandboni-SCM works with Git interface to get Change Scope

* Finds appropriate RevisionId for 'FROM' and 'TO' constants [LATEST_PUSH, LATEST_COMMIT, LOCAL_CHANGES_NOT_COMMITTED]
* Calls Git interface command to get Diff Entries list
* Computes change scope

#### Example of change scope
> [INFO] Revision scope: FROM: 78bedf937f, TO: ed24728d09\
> [INFO] Change scope:\
> com/sandboni/core/GitDiff.java:ADD:[256, 257, 258, 259, 36, 260, 261, 262, 263, 264, 25, 252, 253, 254, 255]\
> com/sandboni/core/GitDiff.java:MODIFY:[210, 211, 212, 213, 214, 215, 216, 217, 218, 219, 220, 221, 222, 223]


### Engine
The Engine implements the first Sandboni design principle - Principle of Least Effort- by applying the static JVM byte code analysis without actually executing it. This is an exceptionally efficient way to build a CDG and detect change-related tests. Consequently, for a low penalty in time and compute resources, we can execute the Sandboni filter just-in-time and every time we derive a change code coverage. The stateless engine does not need persistent stores, in-memory caches, and extensive synchronizations. This makes our task much easer and we can fully focus on the algorithm's complexities

#### Static analysis technique 
* Processor - the coordinator between the other parts - every interaction between other components happens through the Processor
* Context - shared information about the CDG
* GitInterface - the client API to the SCM inspector, returns details about what files were changed, change type [add, delete, rename/move] and line numbers
* Finder - finders read byte code and creates links between nodes. For byte code files (i.e. *.class), nodes are interfaces, abstract classes, and their implementations, methods, and instance and class variables
* Connector - connectors create links between the vertexes that byte code inspection could not identify
* Builder - constructs the graph and coordinates all graph's operations