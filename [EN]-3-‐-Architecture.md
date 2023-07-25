# About

The technologies and architecture standards used in this project seek to follow the best practices in the development of corporate software.

The solution is divided into two layers, client (Front-end) and server (Back-end).

Development in both follows a logical and well-defined structure of projects, packages and classes. These can be generated through maven archetypes that streamline the construction of new projects, see [Configuration](https://github.com/Tedros-Box/tedros-apps/wiki/%5BEn%5D-1-%E2%80%90-Configure) how to configure these archetypes.

* Example of project structure generated through archetype:

![Project Structure](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project2.png)

* Server layer projects (Back-end):

![Project Structure](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_back.png)

* Client layer projects (Front-end):

![Project Framework](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_front.png)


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


```mermaid
 C4Context
      title System Context diagram for Tedros System
      Enterprise_Boundary(b0, "Company Boundary") {
       
        System_Boundary(b1, "Tedros") {
			System(core, "Core","Users, Preferences, Themes, Notify, Teros")
            System(ext, "Extensions", "Location, Documents ")
          	System(per,"Person","Customers, Individual, Legal Person, Ekployee")
        	System(stck,"Stock","Products, Inventory")
        	System(serv,"Services","Payment Plans, Services, Contracts")
        }
        System_Boundary(srv,"Server Application"){
			System(coreEjb, "core-ejb-ear")
			System(extEjb, "extension-ejb-ear")
			System(perEjb, "person-ejb-ear")
			System(stckEjb, "stock-ejb-ear")
			System(servEjb, "services-ejb-ear")
        }

		System_Boundary(toolsSrv,"Tools Server"){
			System(smtp, "Microsoft Exchange")
			System(chat, "Chat Server")
			SystemDb(db, "Relational database")
        }

      }

BiRel(core,chat,"socket")
Rel(chat,coreEjb,"lookup")
Rel(coreEjb, smtp, "uses")
Rel(core, coreEjb, "lookup")
Rel(ext, extEjb, "lookup")
Rel(ext, coreEjb, "lookup")
Rel(extEjb, coreEjb, "uses")
Rel(ext, core, "uses")
Rel(per, perEjb, "lookup")
Rel(per, extEjb, "lookup")
Rel(per, ext, "uses")
Rel_L(per, core, "uses")
Rel(perEjb, coreEjb, "uses")
Rel(stck, coreEjb, "lookup")
Rel(stck, stckEjb, "lookup")
Rel(stck, perEjb, "lookup")
Rel(stck, extEjb, "lookup")
Rel(stckEjb, coreEjb, "uses")
Rel(stck, per, "uses")
Rel(stck, ext, "uses")
Rel(stck, core, "uses")
Rel(serv, coreEjb, "lookup")
Rel(serv, servEjb, "lookup")
Rel(serv, perEjb, "lookup")
Rel(serv, extEjb, "lookup")
Rel(servEjb, coreEjb, "uses")
Rel(serv, per, "uses")
Rel(serv, ext, "uses")
Rel(serv, core, "uses")

Rel(coreEjb,db, "connect")
Rel(servEjb,db, "connect")
Rel(perEjb,db, "connect")
Rel(extEjb,db, "connect")
Rel(stckEjb,db, "connect")

UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="4")
```