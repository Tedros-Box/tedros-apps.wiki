# Sobre

As tecnologias e padrões de arquitetura utilizadas neste projeto procura seguir as melhores praticas no desenvolvimento de softwares corporativos.

A solução esta dividida em duas camadas, cliente (Front-end) e servidor (Back-end).

O desenvolvimento em ambos segue uma estrutura logica e bem definida de projetos, pacotes e classes. Estes podem ser gerados através de archetypes maven que agilizam a construção de novos projetos, veja em [Configuração](https://github.com/Tedros-Box/tedros-apps/wiki/Configura%C3%A7%C3%A3o) como configurar estes archetypes.

* Exemplo de estrutura de projeto gerado atraves do archetype:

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