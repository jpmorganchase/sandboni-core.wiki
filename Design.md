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
