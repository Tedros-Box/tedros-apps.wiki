# Topologia 

```mermaid
graph LR
A[Client 1] -- Request--> B((Server))
B -- Result --> A
C[Client 2] -- Request --> B
B -- Result --> C

```

# Service
```mermaid
graph TD
A(App) --> B[/ServiceLocator/]
B --> C[Stateless EJB Bean]
  subgraph Application Server
  C
  end
```

# Diagramas

## Back-end

### Entidades

```mermaid
classDiagram

class ITModel {
<<interface>>
} 

class ITEntity{
<<interface>>
+ isNew() boolean
+ getId() Long
+ setId(Long)
}

ITEntity --> ITModel

```