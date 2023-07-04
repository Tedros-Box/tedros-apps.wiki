# About

The technologies and architecture standards used in this project seek to follow the best practices in the development of corporate software.

The solution is divided into two layers, client (Front-end) and server (Back-end).

Development in both follows a logical and well-defined structure of projects, packages and classes. These can be generated through maven archetypes that streamline the construction of new projects, see [Configuration](https://github.com/Tedros-Box/tedros-apps/wiki/Configure) how to configure these archetypes.

* Example of project structure generated through archetype:

![Project Structure](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project2.png)

* Server layer projects (Back-end):

![Project Structure](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_back.png)

* Client layer projects (Front-end):

![Project Structure](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_front.png)


## Topology

**Client x Server**, where on the client we have the `Tedros Box` system and on the server a set of `Ejb Beans` prepared to meet different scenarios and corporate needs.

```mermaid
graph LR
A[Client 1] -- Request--> B((Server))
B -- Result --> A
C[Client 2] -- Request --> B
B -- Result --> C

```
### Client
**Technical features**
* Java 8
* JavaFX 8
* Jasper Reports 5.6.0

#### Context
```mermaid
stateDiagram-v2
    [*] --> TedrosBox
    TedrosBox --> TedrosContext
    TedrosContext --> TedrosAppManager
    state TedrosAppManager {
      [*]--> TAppContext
      TAppContext --> TModuleContext
      TAppContext --> TAppDescriptor
      TModuleContext --> opened_TViewContext
      TModuleContext --> TModuleDescriptor
      TModuleDescriptor --> list_ofAll_TViewDescriptor
      opened_TViewContext --> TViewDescriptor
    } 
```
### Server
**Technical features**
* Java 8
* EJB 3.0 (OpenEJB)
* JPA 2.0
* Apache TomEE 7.1.3 Webprofile
* H2 Java Database
* EclipseLink

### Integration

The communication between these two layers is performed via JNDI through the `ServiceLocator`.


```mermaid
graph TD
A(App) --> B[/ServiceLocator/]
B --> C[Stateless EJB Bean]
  subgraph Application Server
  C
  end
```
```mermaid
classDiagram
class ServiceLocator {
-InitialContext ctx
-ServiceLocator locator$
-String URL$ 
-String IP$
+getInstance()$ ServiceLocator 
+lookup(String) ~E~ E
+close()
}
```