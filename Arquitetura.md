
```mermaid
graph LR
A[Client 1] -- Request--> B((Server))
B -- Result --> A
C[Client 2] -- Request --> B
B -- Result --> C

```
```mermaid
graph TD
A(App) --> B[/ServiceLocator/]
B --> C[Stateless EJB Bean]
  subgraph Application Server
  C
  end
```