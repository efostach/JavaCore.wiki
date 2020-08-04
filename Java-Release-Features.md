| Area | Version | New Feature | Description |
|------|---------|-------------|-------------|
| Collections | Java 9 | Factory Methods for Immutable List, Set, Map and Map.Entry | `List immutableList = List.of();` <BR> `List immutableList = List.of("one","two","three");`|
| Interfaces | Java 7 | Constant variables & Abstract methods | We couldn’t provide method implementations in interfaces. <BR> If we want to provide a default method with implementation, we had to go for abstract class only. <BR> The interface can have only two kinds of things: <BR>1. Constant variables <BR> 2. Abstract methods|
| Interfaces | Java 8 | Default & Static methods | We need to use the 'default' keyword to define a method with the implementation. <BR> The interface can have only four kinds of things: <BR>1. Constant variables <BR> 2. Abstract methods <BR> 3. Default methods <BR> 4. Static methods|
| Interfaces | Java 9 | Private methods |  We can write private and private static methods in an interface using a 'private' keyword. <BR> _The interface can have only six kinds of things:_ <BR> 1. Constant variables <BR> 2. Abstract methods <BR> 3. Default methods <BR> 4. Static methods <BR> 5. Private methods <BR> 6. Private Static methods <BR> _Rules to define private methods in an Interface:_|
| | | Module System | |
| | | API Improvements | |
| | | Try With Resources Improvement | |
| | | CompletableFuture API Improvements | |
| | | Reactive Streams | |