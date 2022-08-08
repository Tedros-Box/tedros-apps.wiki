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


## Modelo

**Cliente x Servidor**, onde no cliente temos o sistema `Tedros Box` e no servidor um conjunto de `APIs` preparados para atender diversos cenários e necessidades corporativas.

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
# Diagramas

## Back-end

### Modelos e Entidades Base

Todas as entidades de persistencia (jpa entity) e modelos (model POJO) herdam de `ITModel`.

* Contratos (Interfaces)
```mermaid
classDiagram
direction LR
class ITModel {
<<interface>>
} 

class ITEntity{
<<interface>>
+isNew() boolean
+getId() Long
+setId(Long)
+getVersionNum() Integer
+setVersionNum(Integer)
+getLastUpdate() Date
+setLastUpdate(Date)
+getInsertDate() Date
+setInsertDate(Date)
+getOrderBy() List~String~
+addOrderBy(String)
+setOrderBy(List~String~)
}
class ITByteBaseModel {
<<interface>>
+getBytes()[] byte
+setBytes([]byte)
}
class ITFileBaseModel {
<<interface>>
+getFileName() String
+setFileName(String)
+getFileExtension() String
+setFileExtension(String)
+getFileSize() Long
+setFileSize(Long)
+getByte() ITByteBaseModel 
+setByte(ITByteBaseModel)
}
class ITByteModel{
<<interface>>
}
class ITFileModel{
<<interface>>
+getFile() File
+setFile(File)
+getByteModel() ITByteModel
+setByteModel(ITByteModel)
+getFilePath() String
+setFilePath(String)
}
class ITImportModel {
<<interface>>
+getRules() String
+setRules(String)
+getFile() ITFileEntity 
+setFile(ITFileEntity)
}
class ITReportItemModel~M extends ITModel~{
<<interface>>
+getModel() M
}
class ITReportModel~M extends ITReportItemModel~ {
<<interface>>
+getOrderBy() String
+getOrderType() String
+getResult() List~M~
}
class ITFileEntity {
<<interface>>
+getByteEntity() ITByteEntity 
+setByteEntity(ITByteEntity)
+getDescription() String
+setDescription(String)
+getOwner() String
+setOwner(String)
}
class ITByteEntity
<<interface>> ITByteEntity
class  ITIntegrable {
<<interface>>
+setIntegratedEntityId(Long)
+setIntegratedEntity(String)
+setIntegratedModelView(String)
+setIntegratedModulePath(String)
+setIntegratedDate(Date)
+setIntegratedAppUUID(String)
+getIntegratedEntityId() Long
+getIntegratedEntity() String
+getIntegratedModelView() String
+getIntegratedModulePath() String
+getIntegratedDate() Date
+getIntegratedAppUUID() String
+getIntegratedViewName() String
+setIntegratedViewName(String)
}

ITReportModel --|> ITModel
ITReportItemModel --|> ITModel
ITImportModel --|> ITModel 
ITFileEntity --|> ITEntity 
ITFileEntity --|> ITFileBaseModel
ITEntity --|> ITModel 
ITByteEntity --|> ITEntity 
ITByteEntity --|> ITByteBaseModel
ITByteModel --|> ITModel
ITByteModel --|> ITByteBaseModel
ITFileModel --|> ITModel
ITFileModel --|> ITFileBaseModel
```
* Implementação 

Toda entidade de persistência devera estender de `TEntity`.

**Obs.** A chave primaria (primary key) é de responsabilidade da super classe `TEntity` e pode ser acessado pelos métodos `get` e `set` do atributo `id`. Desta forma, se for preciso, ao invés de chaves compostas utilize chaves únicas (unique keys).

```mermaid
classDiagram
direction LR
class ITModel 
<<interface>> ITModel
class ITEntity 
<<interface>> ITEntity 
class ITByteBaseModel 
<<interface>> ITByteBaseModel 
class ITFileBaseModel 
<<interface>> ITFileBaseModel 
class ITByteModel
<<interface>> ITByteModel
class ITFileModel
<<interface>> ITFileModel
class ITImportModel 
<<interface>> ITFileModel
class ITReportItemModel~M extends ITModel~
<<interface>> ITReportItemModel~M extends ITModel~
class ITReportModel~M extends ITReportItemModel~ 
<<interface>> ITReportModel~M extends ITReportItemModel~ 
class ITFileEntity 
<<interface>> ITFileEntity 
class ITByteEntity
<<interface>> ITByteEntity
class  ITIntegrable
<<interface>> ITIntegrable

class TEntity 
class TByteEntity
class TFileEntity
class TReceptiveEntity
class TFileModel
class TByteModel
class TReportModel~M extends ITReportItemModel~ 
<<abstract>> TReportModel~M extends ITReportItemModel~

TReportModel ..|> ITReportModel

TFileModel ..|> ITFileModel
TByteModel ..|> ITByteModel

TFileEntity --|> TEntity
TFileEntity ..|> ITFileEntity
TEntity ..|> ITEntity
TByteEntity --|> TEntity
TByteEntity ..|> ITByteEntity
TReceptiveEntity --|> TEntity
TReceptiveEntity ..|> ITIntegrable

ITReportModel --|> ITModel
ITReportItemModel --|> ITModel
ITImportModel --|> ITModel 
ITFileEntity --|> ITEntity 
ITFileEntity --|> ITFileBaseModel
ITEntity --|> ITModel 
ITByteEntity --|> ITEntity 
ITByteEntity --|> ITByteBaseModel
ITByteModel --|> ITModel
ITByteModel --|> ITByteBaseModel
ITFileModel --|> ITModel
ITFileModel --|> ITFileBaseModel
```
### Camada de persistência
A camada de persistência ou repositórios utiliza o pattern EAO (Entity Access Object) mais conhecido como DAO (Data Access Object).

**Características técnicas:**
- CDI Bean

```mermaid
classDiagram

class ITGenericEAO~E extends ITEntity~ {
<<interface>>
+getEntityManager() EntityManager
+findById(E) E
+find(E) E
+findAll(E) List~E~
+persist(E)
+merge(E) E
+remove(E)
+listAll(Class~extends ITEntity~) List~E~
+pageAll(E, int, int, boolean) List~E~
+findAll(E, int, int, boolean, boolean) List~E~
+countFindAll(E, boolean) Integer
+countAll(Class~ extends ITEntity~) Long
}

class TGenericEAO~E extends ITEntity~{
+beforePersist(E)
+afterPersist(E)
+beforeRemove(E)
+afterRemove(E)
+beforeMerge(E)
+afterMerge(E)
+afterFind(E)
+afterListAll(List~E~)
+afterFindAll(List~E~)
+afterPageAll(List~E~)
#executeAndGetList(ReadAllQuery) List~E~
#executeAndGetList(CriteriaQuery) List~E~
#executeAndGet(ReadAllQuery) T
#executeAndGet(CriteriaQuery~T~) T
}

TGenericEAO ..|> ITGenericEAO
```
### Camada de negocio
A camada de negocio ou business layer é responsável pelo tratamento da informação, se necessário, antes de ser enviada a camada de persistência. 
Por exemplo o metodo `save` verifica a entidade e se ela for nova chama o metodo `persist` do `eao` senão envia para o `merge`.

**Características técnicas:**
- CDI Bean

```mermaid
classDiagram

class ITGenericBO~E extends ITEntity~ {
<<interface>>
+getEao()* ITGenericEAO~E~
+findById(E) E
+find(E) E
+findAll(E) List~E~
+save(E) E
+remove(E)
+listAll(Class~extends ITEntity~) List~E~
+pageAll(E, int, int, boolean) List~E~
+findAll(E, int, int, boolean, boolean) List~E~
+countFindAll(E, boolean) Integer
+countAll(Class~ extends ITEntity~) Long
}

class TGenericBO~E extends ITEntity~{
<<abstract>>
}

TGenericBO ..|> ITGenericBO
```
* Business Object responsável por ler um arquivo xls, xlsx ou csv para importação.
```mermaid
classDiagram
class TImportFileEntityBO~E extends ITEntity~  {
<<abstract>>
#getEntityClass()* Class~E~
#getBusinessObject()* ITGenericBO~E~
+getImportModelClass()* Class~extends ITImportModel~
+getImportRules() ITImportModel 
+importFile(ITFileEntity) List~E~
#processCsvRow(String[]) E
#prepareNumberValue(Class~extends Number~, String) String
#processXlsRow(Row) E
#isTypeOf(Class, Class)$ boolean
}
		
```
### Camada de serviços
A camada de serviços ou service layer é responsável pelo contexto transacional aqui é definido quais métodos precisam ou não de uma transação.

**Características técnicas:**
- Local Stateless Bean
- Somente os métodos `save` e `remove` requer transação

```mermaid
classDiagram

class ITEjbService~E extends ITEntity~ {
<<interface>>
+findById(E) E
+find(E) E
+findAll(E) List~E~
+save(E) E
+remove(E)
+listAll(Class~extends ITEntity~) List~E~
+pageAll(E, int, int, boolean) List~E~
+findAll(E, int, int, boolean, boolean) List~E~
+countFindAll(E, boolean) Integer
+countAll(Class~ extends ITEntity~) Long
}

class TEjbService~E extends ITEntity~{
<<abstract>>
+getBussinesObject()* ITGenericBO~E~
}

TEjbService ..|> ITEjbService
```
### Camada de controle
A camada de controle é responsável por disponibilizar os serviços externamente, isto é, o ponto de entrada e saída do backend.
Esta camada é dividida em duas partes, dois pacotes (jar) distintos, um com as interfaces a serem disponibilizadas aos aplicativos (clientes) e outro pacote (jar) com a implementação destas interfaces. 

**Características técnicas:**
- Remote Stateless Ejb Bean
- Não aceita transações

```mermaid
classDiagram
direction LR
class ITBaseController 
<<interface>> ITBaseController 

class ITSecurity {
<<interface>>
getSecurityController() ITSecurityController 
}
class ITSecurityController{
<<interface>>
+isAccessGranted(TAccessToken) boolean
+isPolicieAllowed(TAccessToken, String, String...) boolean
}

%% Disponibiliza beans não seguros
class ITEjbController~E extends ITEntity~ {
<<interface>>
+findById(E) TResult
+find(E) TResult
+findAll(E) TResult~List~
+save(E) TResult
+remove(E) TResult
+listAll(Class~extends ITEntity~) TResult
+pageAll(E, int, int, boolean) TResult
+findAll(E, int, int, boolean, boolean) TResult
}

%% Disponibiliza beans seguros
class ITSecureEjbController~E extends ITEntity~ {
<<interface>>
+findById(TAccessToken, E) TResult
+find(TAccessToken, E) TResult
+findAll(TAccessToken, E) TResult~List~
+save(TAccessToken, E) TResult
+remove(TAccessToken, E) TResult
+listAll(Class~extends ITEntity~) TResult
+pageAll(TAccessToken, E, int, int, boolean) TResult
+findAll(TAccessToken, E, int, int, boolean, boolean) TResult
}

class ITEjbImportController~E extends ITEntity~ {
<<interface>>
+getImportRules(TAccessToken) TResult
+importFile(TAccessToken, ITFileEntity) TResult
}

class ITEjbReportController~M extends ITModel~ {
<<interface>>
+process(TAccessToken, M) TResult~M~
}

class TEjbController~E extends ITEntity~{
<<abstract>>
+getService()* ITEjbService~E~
#processException(E, Exception) T
}

class TSecureEjbController~E extends ITEntity~{
<<abstract>>
+getService()* ITEjbService~E~
#processException(TAccessToken, E, Exception) T
#isTheCause(Throwable, Class~? extends Throwable~) boolean
}

class TEjbImportController~E extends ITEntity~{
<<abstract>>
+getService()* ITEjbImportService~E~
}

class TSecurityController{
-TSecurityService serv
}

ITEjbController --|> ITBaseController
ITSecureEjbController --|> ITBaseController

TEjbController ..|> ITEjbController
TSecureEjbController ..|> ITSecureEjbController
TSecurityController ..|> ITSecurityController
TEjbImportController ..|> ITEjbImportController
TEjbImportController ..|> ITSecurity

```
* **Segurança**

A segurança nesta camada é definida por dois níveis:
1. _**Autenticação**_, quando um usuário realiza login é retornado um `TAccessToken` que é solicitado nos métodos dos beans do tipo ITSecureEjbController.
2. _**Permissão**_, os beans seguros nesta camada podem validar as permissões a nível de acesso a formulários, views, modulo e ações (salvar, remover, etc). 

```mermaid
classDiagram

class TAccessToken {
- String token
+getToken() String
}
```

* **Retorno**

Todos os métodos nesta camada retornam uma instancia de `TResult` com o resultado da operação.

```mermaid
classDiagram

class TResult~E~{
-boolean priorityMessage
-TState state
-String message
-E value

+getState() TState
+setState(TState)
+getMessage() String
+setMessage(String)
+getValue() E
+setValue(E)
+isPriorityMessage() boolean
+setPriorityMessage(boolean)
}

class TState {
<<enumeration>>
SUCCESS
ERROR
OUTDATED
WARNING
}

TResult --> TState
```
## Front-end

### Model View

```mermaid
classDiagram

class ITModelView~M extends ITModel~ {
<<interface>>
+getDisplayProperty() SimpleStringProperty 
+removeAllListener()
+removeListener(String) T
+getListenerKeys() Map~String, Set~
+getListenerRepository() TObjectRepository 
+addListener(String, InvalidationListener)
+addListener(String, ChangeListener)
+addListener(String, MapChangeListener)
+addListener(String, SetChangeListener)
+addListener(String, ListChangeListener)
+getProperty(String) Observable 
}

class TModelView~M extends ITModel~{
<<abstract>>
+getModelViewId() String
+setModelViewId(String)
+setId(SimpleLongProperty)*
+getId()* SimpleLongProperty 
+getDisplayProperty()* SimpleStringProperty 
#formatFieldsToDisplay(String, ObservableValue...)
+getModel() M
+reload(M)
+reflectionHashCode(String...) int
+getLastHashCode() int
+isChanged() boolean
+lastHashCodeProperty() SimpleIntegerProperty
+loadedProperty() SimpleLongProperty 
#registerProperty(String, Observable)
#isClassAModel(Class) boolean 
#isClassAnEntity(Class) boolean 
#isClassAFileBaseModel(Class) boolean
#isClassAFileModel(Class) boolean 
#isClassAFileEntity(Class) boolean 
#buildLastHashCode()
#setLastHashCode(int)
#setLastHashCodeProperty(SimpleIntegerProperty)
}
class TEntityModelView~E extends ITEntity~{
<<abstract>>	
+getEntity() E
}
TModelView ..|> ITModelView
TEntityModelView --|> TModelView
```

## Front-end

### Model View

```mermaid
classDiagram

class ITModelView~M extends ITModel~ {
<<interface>>
+getDisplayProperty() SimpleStringProperty 
+removeAllListener()
+removeListener(String) T
+getListenerKeys() Map~String, Set~
+getListenerRepository() TObjectRepository 
+addListener(String, InvalidationListener)
+addListener(String, ChangeListener)
+addListener(String, MapChangeListener)
+addListener(String, SetChangeListener)
+addListener(String, ListChangeListener)
+getProperty(String) Observable 
}

class TModelView~M extends ITModel~{
<<abstract>>
+getModelViewId() String
+setModelViewId(String)
+setId(SimpleLongProperty)*
+getId()* SimpleLongProperty 
+getDisplayProperty()* SimpleStringProperty 
#formatFieldsToDisplay(String, ObservableValue...)
+getModel() M
+reload(M)
+reflectionHashCode(String...) int
+getLastHashCode() int
+isChanged() boolean
+lastHashCodeProperty() SimpleIntegerProperty
+loadedProperty() SimpleLongProperty 
#registerProperty(String, Observable)
#isClassAModel(Class) boolean 
#isClassAnEntity(Class) boolean 
#isClassAFileBaseModel(Class) boolean
#isClassAFileModel(Class) boolean 
#isClassAFileEntity(Class) boolean 
#buildLastHashCode()
#setLastHashCode(int)
#setLastHashCodeProperty(SimpleIntegerProperty)
}
class TEntityModelView~E extends ITEntity~{
<<abstract>>	
+getEntity() E
}
TModelView ..|> ITModelView
TEntityModelView --|> TModelView
```

### View

```mermaid
classDiagram
direction LR
class ITView~P extends ITPresenter~{
<<interface>>
+tInitializePresenter()
+gettPresenter() P
+tShowModal(Node, boolean)
+tHideModal()
+tModalVisibleProperty() ReadOnlyBooleanProperty 
+gettProgressIndicator() TProgressIndicator 
+gettViewId() String
+settViewId(String)
+gettFormSpace() StackPane 
+gettFxmlURL() URL
+settFxmlURL(URL)
+tLoad()
+settState(TViewState)
+gettState() TViewState 
+tStateProperty() ReadOnlyObjectProperty~TViewState~	
}
class ITDynaView~M extends TModelView~{
<<interface>>
+gettLayout() VBox
+settLayout(VBox)
+gettHeaderContent() StackPane 
+settHeaderContent(StackPane)
+gettHeaderVerticalLayout() VBox 
+settHeaderVerticalLayout(VBox)
+gettHeaderHorizontalLayout() HBox 
+settHeaderHorizontalLayout(HBox)
+gettViewTitleLayout() HBox 
+settViewTitleLayout(HBox)
+gettViewTitle() Label 
+settViewTitle(Label)
+gettHeaderToolBar() ToolBar 
+settHeaderToolBar(ToolBar)
+gettContent() StackPane 
+settContent(StackPane)
+gettContentLayout() BorderPane 
+settContentLayout(BorderPane)
+gettTopContent() StackPane 
+settTopContent(StackPane)
+gettCenterContent() StackPane 
+settCenterContent(StackPane)
+gettRightContent() StackPane 
+settRightContent(StackPane)
+gettBottomContent() StackPane 
+settBottomContent(StackPane)
+gettLeftContent() StackPane 
+settLeftContent(StackPane)
+gettFormSpace() StackPane 
}
class ITGroupView~P extends ITGroupPresenter~{
<<interface>>
+gettGroupTitle() Label 
+settGroupTitle(Label)
+gettGroupToolbar() ToolBar 
+settGroupToolbar(ToolBar)
}

class ITGroupViewItem {
<<interface>>
+getViewClass() Class~? extends ITView~
+setViewClass(Class~? extends ITView~)
+getModelViewClass() Class~? extends ITModelView>~
+setModelViewClass(Class~? extends ITModelView~)
+getButtonTitle() String
+setButtonTitle(String)
+setJoinHeader(boolean)
+isJoinHeader() boolean 
+getId() String 
+setId(String)
+getViewInstance(ITModule) ITView
+isViewInitialized() boolean 
+viewInitializedProperty() ReadOnlyBooleanProperty 
+getPresenterClass() Class~? extends ITPresenter~
+setPresenterClass(Class~? extends ITPresenter~)
+gettGroupView() ITGroupView 
+settGroupView(ITGroupView)
+setModule(ITModule)
+getModule() ITModule 
}
class TView~P extends ITPresenter~ {
<<abstract>>
-URL fxmlURL
-String tViewId
-P presenter
-TModalPane modalPane
-TProgressIndicator progressIndicator
-SimpleObjectProperty~TViewState~ stateProperty
}
class TDynaView~M extends TModelView~{
-String FXML$
-String FXML2$
-VBox tLayout;
-StackPane tHeaderContent;
-VBox tHeaderVerticalLayout;
-HBox tHeaderHorizontalLayout;
-HBox tViewTitleLayout
-Label tViewTitle
-ToolBar tHeaderToolBar
-StackPane tContent
-BorderPane tContentLayout
-StackPane tTopContent
-StackPane tCenterContent
-StackPane tRightContent
-StackPane tBottomContent
-StackPane tLeftContent
-StackPane tFormSpace
}
class TDynaGroupView~M extends TModelView~{
-String FXML$
}
class TGroupView~P extends ITGroupPresenter~{
-String FXML$
-BorderPane tContentPane8
-Label tGroupTitle
-ToolBar tGroupToolbar
-StackPane tFormSpace
}
class ITPresenter~V extends ITView~ {
<<interface>>
+initialize()
+loadView()
+setViewLoaded(boolean)
+isViewLoaded() boolean 
+viewLoadedProperty() ReadOnlyBooleanProperty 
+getView() V
+setView(V)
+getModule() ITModule 
+setModule(ITModule)
+loadModelView(ITModelView)
+invalidate() boolean 
+canInvalidate() String 
}
class ITDynaPresenter~M extends TModelView~ {
<<interface>>
+getDecorator() ITDecorator~TDynaPresenter~
+getBehavior() ITBehavior~M, TDynaPresenter~
+getModelClass() Class~? extends ITModel~
+canInvalidate() String 
}
class ITGroupPresenter~V extends ITView~ {
<<interface>>
+lookupAndLoadModelView(M)
+lookupAndShowView(Class~M~)
+setViewTitle(String)
+getViewTitle() String 
+getGroupViewItemList() ObservableList~ITGroupViewItem~
+setGroupViewItemList(ObservableList~ITGroupViewItem~)
+viewTitleProperty() ReadOnlyStringProperty 
}

class ITDecorator~P extends ITPresenter~ {
<<interface>>
+getPresenter() P
+setPresenter(P)
+getView() ITView
+decorate()
+getScreenSaverPane() StackPane 
+showScreenSaver()
+getApplicationUUID() String
}
class ITBehavior~M extends TModelView, P extends ITPresenter~ {
<<interface>>
+getPresenter() P
+setPresenter(P)
+getView() ITView
+setModelView(ITModelView)
+removeAllListenerFromModelView()
+removeAllListenerFromModelViewList()
+removeListenerFromModelView(String) T
+getModelView() T
+getListenerRepository() TObjectRepository 
+loadModelView(ITModelView)
+setViewMode(TViewMode)
+getViewMode() TViewMode 
+setModelViewList(ObservableList~M~)
+getModels() ObservableList~M~
+load()
+getFormName() String
+setForm(ITModelForm)
+getForm() ITModelForm~M~
+getApplicationUUID() String
+invalidate() boolean
+canInvalidate() String
}
class TDynaPresenter~M extends TModelView~{
-ITDecorator~TDynaPresenter~ decorator;
-ITBehavior~M, TDynaPresenter~ behavior;
-M modelView;
-Class~M~ modelViewClass;
-ObservableList~M~ modelViews;
-Class~? extends ITModel~ modelClass;
-TReportProcess tReportProcess;
-TModelProcess tModelProcess;
-TEntityProcess tEntityProcess;
-TEjbService tEjbService;
-TForm tForm;
}
class TGroupPresenter {
-SimpleBooleanProperty viewLoadedProperty
-SimpleStringProperty tViewTitle
-TGroupView<ITGroupPresenter> mainView
-ObservableList<ITGroupViewItem> groupViewItemList
-TLanguage iEngine
-ITModule module
-ITGroupViewItem itemSelected
-HBox headerPaneJoined
-Node[] headerItensJoined
}

ITDynaView --|> ITView
ITGroupView --|> ITView 
TView ..|> ITView
ITGroupPresenter --|> ITPresenter
TPresenter ..|> ITPresenter 
TPresenter <--> TView
TDynaGroupView --|> TDynaView
TDynaView --|> TView
TDynaView ..|> ITDynaView
TGroupView --|> TView
TGroupView ..|> ITGroupView
TGroupPresenter ..|> ITGroupPresenter 
TGroupPresenter ..* "1..*" ITGroupViewItem
TDynaPresenter --|> TPresenter
TDynaPresenter ..|> ITDynaPresenter
TDynaPresenter --> "1" ITDecorator 
TDynaPresenter --> "1" ITBehavior
```
