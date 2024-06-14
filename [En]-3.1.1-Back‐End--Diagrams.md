## Sequence diagram
### Calling the save service

Access to services on the server is performed through the ServiceLocator class.

```mermaid
sequenceDiagram
	participant Client
    participant ServiceLocator
    participant IProductController
    Client->>ServiceLocator: getInstance()
    activate ServiceLocator
    ServiceLocator-->>Client: instance:ServiceLocator
    deactivate ServiceLocator
    Client->>ServiceLocator: lookup(IProductController.JNDI_NAME)
    activate ServiceLocator
    ServiceLocator-->>Client: proxy:IProductController
	deactivate ServiceLocator
    Client->>IProductController: save(accessToken,product)
    activate IProductController
    IProductController-->>Client: TResult<Product>
    deactivate IProductController
    Client-xServiceLocator: close()
```

**Save flow in server services layer**

```mermaid
sequenceDiagram
    participant ProductController
    participant ProductService
    participant ProductBO
    participant ProductEAO
    ProductController->>ProductService: save(token, product)
    Note over ProductController,ProductService: Opens a Transaction
    activate ProductService
    ProductService->>ProductBO: save(product)
    activate ProductBO
    alt product.isNew()==true
    ProductBO->>ProductEAO: persist(product)
    activate ProductEAO
    ProductEAO-->>ProductBO: product
    deactivate ProductEAO
    else product.isNew()==false
    ProductBO->>ProductEAO: merge(product)
    activate ProductEAO
	ProductEAO-->>ProductBO: product
    deactivate ProductEAO
    end
    ProductBO-->>ProductService: product
    deactivate ProductBO
    ProductService-->>ProductController: product
    Note over ProductService,ProductController: Closes the Transaction
    deactivate ProductService
```
## Class diagram
### Models and Base Entities

All persistence entities (jpa entity) and models (model POJO) inherit from `ITModel`.

* Contracts (Interfaces)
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
* Implementation

Every persistence entity must extend from `TEntity`.

**Note.** The primary key is the responsibility of the `TEntity` super class and can be accessed by the `get` and `set` methods of the `id` attribute. In this way, if necessary, instead of composite keys, use unique keys.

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
### Persistence layer
The persistence layer or repositories uses the EAO (Entity Access Object) pattern better known as DAO (Data Access Object).

**Technical features:**
- CDI Bean

```mermaid
classDiagram

class ITGenericEAO~E extends ITEntity~{
<<interface>>
+getEntityManager() EntityManager
+findById(E) E
+find(E) E
+findAll(E) List~E~
+persist(E)
+merge(E) E
+remove(E)
+search(TSelect~E~ sel) List~E~
+search(TSelect~E~, int, int) List~E~
+listAll(Class~E~) List~E~
+pageAll(E, int, int, boolean) List~E~
+findAll(E, int, int, boolean, boolean) List~E~
+countFindAll(E, boolean) Integer
+countAll(Class~E~) Long
+countSearch(TSelect~E~) Long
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
### Business layer
The business layer is responsible for processing the information, if necessary, before being sent to the persistence layer.
For example the `save` method checks the entity and if it is new it calls the `persist` method of `eao` otherwise it sends it to `merge`.

**Technical features:**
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
+search(TSelect~E~ sel) List~E~
+search(TSelect~E~, int, int) List~E~
+listAll(Class~E~) List~E~
+pageAll(E, int, int, boolean) List~E~
+findAll(E, int, int, boolean, boolean) List~E~
+countFindAll(E, boolean) Integer
+countAll(Class~E~) Long
+countSearch(TSelect~E~) Long
}

class TGenericBO~E extends ITEntity~{
<<abstract>>
}

TGenericBO ..|> ITGenericBO
```
* Business Object responsible for reading an xls, xlsx or csv file for import.
```mermaid
classDiagram
class TImportFileEntityBO~E extends ITEntity~  {
<<abstract>>
#getEntityClass()* Class~E~
#getBusinessObject()* ITGenericBO~E~
+getImportModelClass()* Class~ITImportModel~
+getImportRules() ITImportModel 
+importFile(ITFileEntity) List~E~
#processCsvRow(String[]) E
#prepareNumberValue(Class~Number~, String) String
#processXlsRow(Row) E
#isTypeOf(Class, Class)$ boolean
}
		
```
### Services layer
The services layer is responsible for the transactional context, here it is defined which methods need or do not need a transaction.

**Technical features:**
- Local Stateless Bean
- Only `save` and `remove` methods require transaction

```mermaid
classDiagram

class ITEjbService~E extends ITEntity~ {
<<interface>>
+findById(E) E
+find(E) E
+findAll(E) List~E~
+save(E) E
+remove(E)
+search(TSelect~E~ sel) List~E~
+search(TSelect~E~, int, int) List~E~
+listAll(Class~E~) List~E~
+pageAll(E, int, int, boolean) List~E~
+findAll(E, int, int, boolean, boolean) List~E~
+countFindAll(E, boolean) Integer
+countAll(Class~E~) Long
+countSearch(TSelect~E~) Long
}

class TEjbService~E extends ITEntity~{
<<abstract>>
+getBussinesObject()* ITGenericBO~E~
}

TEjbService ..|> ITEjbService
```
### Control layer
The control layer is responsible for making services available externally, that is, the entry and exit point of the backend.
This layer is divided into two parts, two distinct packages (jar), one with the interfaces to be made available to applications (clients) and another package (jar) with the implementation of these interfaces.

**Technical features:**
- Remote Stateless Ejb Bean
- Does not accept transactions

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

%% Serves insecure beans
class ITEjbController~E extends ITEntity~ {
<<interface>>
+findById(E) TResult
+find(E) TResult
+findAll(E) TResult~List~
+save(E) TResult
+remove(E) TResult
+listAll(Class~E~) TResult
+pageAll(E, int, int, boolean) TResult
+findAll(E, int, int, boolean, boolean) TResult
+search(TSelect~E~, int, int) TResult
+search(TSelect~E~) TResult
}

%% Provides safe beans
class ITSecureEjbController~E extends ITEntity~ {
<<interface>>
+findById(TAccessToken, E) TResult
+find(TAccessToken, E) TResult
+findAll(TAccessToken, E) TResult~List~
+save(TAccessToken, E) TResult
+remove(TAccessToken, E) TResult
+listAll(Class~E~) TResult
+pageAll(TAccessToken, E, int, int, boolean) TResult
+findAll(TAccessToken, E, int, int, boolean, boolean) TResult
+search(TAccessToken, TSelect~E~, int, int) TResult
+search(TAccessToken, TSelect~E~) TResult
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

class ITEjbChartController{
<<interface>>
+process(TAccessToken, TParam) TResult~ITChartModel~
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
#isTheCause(Throwable, Class~Throwable~) boolean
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
* **Security**

Security at this layer is defined by two levels:
1. _**Authentication**_, when a user logs in, a `TAccessToken` is returned, which is requested in the methods of beans of the ITSecureEjbController type.
2. _**Permission**_, the secure beans in this layer can validate access level permissions to forms, views, modules and actions (save, remove, etc).

```mermaid
classDiagram

class TAccessToken {
- String token
+getToken() String
}
```
* **Return**

All methods in this layer return a `TResult` instance with the result of the operation.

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