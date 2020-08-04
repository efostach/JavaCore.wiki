| Area | Version | New Feature | Description |
|------|---------|-------------|-------------|
| Collections | Java 9 | Factory Methods for Immutable List, Set, Map and Map.Entry | `List immutableList = List.of();` <BR> `List immutableList = List.of("one","two","three");`|
| Interfaces | Java 7 | Constant variables & Abstract methods | We couldn’t provide method implementations in interfaces. <BR> If we want to provide a default method with implementation, we had to go for abstract class only. <BR><BR> The interface can have only two kinds of things: <BR>1. Constant variables <BR> 2. Abstract methods|
| Interfaces | Java 8 | Default & Static methods | We need to use the 'default' keyword to define a method with the implementation. <BR><BR> The interface can have only four kinds of things: <BR>1. Constant variables <BR> 2. Abstract methods <BR> 3. Default methods <BR> 4. Static methods|
| Interfaces | Java 9 | Private methods |  We can write private and private static methods in an interface using a 'private' keyword. <BR><BR> _The interface can have only six kinds of things:_ <BR> 1. Constant variables <BR> 2. Abstract methods <BR> 3. Default methods <BR> 4. Static methods <BR> 5. Private methods <BR> 6. Private Static methods <BR><BR> _Rules to define private methods in an Interface:_ <BR> 1. We should use a 'private' modifier to define these methods. <BR> 2. No private and abstract modifiers together, it will give a compiler error. <BR> 3. Private methods must contain a body. <BR> 4. No lesser accessibility than a private modifier. (Useful or accessible only within that interface only. We cannot access or inherit private methods from an interface to another interface or class.)|
| | | Module System | |
| | | API Improvements | |
| | | Try With Resources Improvement | |
| | | CompletableFuture API Improvements | |
| | | Reactive Streams | |