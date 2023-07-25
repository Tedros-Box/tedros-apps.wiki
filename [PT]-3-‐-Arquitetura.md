
# Sobre

As tecnologias e padrões de arquitetura utilizadas neste projeto procura seguir as melhores praticas no desenvolvimento de softwares corporativos.

A solução esta dividida em duas camadas, cliente (Front-end) e servidor (Back-end).

O desenvolvimento em ambos segue uma estrutura logica e bem definida de projetos, pacotes e classes. Estes podem ser gerados através de archetypes maven que agilizam a construção de novos projetos, veja em [Configuração](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-1-%E2%80%90-Configura%C3%A7%C3%A3o) como configurar estes archetypes.

* Exemplo de estrutura de projeto gerado através do archetype:

![Estrutura de projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project2.png)

* Projetos da camada servidor (Back-end):

![Estrutura de projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_back.png)

* Projetos da camada cliente (Front-end):

![Estrutura de projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_front.png)


## Topologia

**Cliente x Servidor**, onde no cliente temos o sistema `Tedros Box` e no servidor um conjunto de `Ejb Beans` preparados para atender diversos cenários e necessidades corporativas.

```mermaid
graph LR
A[Client 1] -- Request--> B((Server))
B -- Result --> A
C[Client 2] -- Request --> B
B -- Result --> C

```
### Cliente
**Características técnicas**
* Java 8
* JavaFX 8
* Jasper Reports 5.6.0

### Servidor
**Características técnicas**
* Java 8
* EJB 3.0 (OpenEJB)
* JPA 2.0
* Apache TomEE 7.1.3 Webprofile
* H2 Java Database
* EclipseLink

### Integração

A comunicação entre estas duas camadas é realizado via JNDI através do `ServiceLocator`.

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