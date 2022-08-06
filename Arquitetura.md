# Topologia 

```mermaid
graph LR
A[Client 1] -- Request--> B((Server))
B -- Result --> A
C[Client 2] -- Request --> B
B -- Result --> C

```

# Service Locator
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

### Modelos e Entidades
* Contratos (Interface)
```mermaid
classDiagram
direction LR
class ITModel {
<<interface>>
} 

class ITEntity{
<<interface>>
+ isNew() boolean
+ getId() Long
+ setId(Long)
+ getVersionNum() Integer
+ setVersionNum(Integer)
+ getLastUpdate() Date
+ setLastUpdate(Date)
+ getInsertDate() Date
+ setInsertDate(Date)
+ getOrderBy() List~String~
+ addOrderBy(String)
+ setOrderBy(List~String~)
}
class ITByteBaseModel {
<<interface>>
+ getBytes()[] byte
+ setBytes([]byte)
}
class ITFileBaseModel {
<<interface>>
+ getFileName() String
+ setFileName(String)
+ getFileExtension() String
+ setFileExtension(String)
+ getFileSize() Long
+ setFileSize(Long)
+ getByte() ITByteBaseModel 
+ setByte(ITByteBaseModel)
}
class ITByteModel{
<<interface>>
}
class ITFileModel{
<<interface>>
+ getFile() File
+ setFile(File)
+ getByteModel() ITByteModel
+ setByteModel(ITByteModel)
+ getFilePath() String
+ setFilePath(String)
}
class ITImportModel {
<<interface>>
+ getRules() String
+ setRules(String)
+ getFile() ITFileEntity 
+ setFile(ITFileEntity)
}
class ITReportItemModel~M extends ITModel~{
<<interface>>
+ getModel() M
}
class ITReportModel~M extends ITReportItemModel~ {
<<interface>>
+ getOrderBy() String
+ getOrderType() String
+ getResult() List~M~
}
class ITFileEntity {
<<interface>>
+ getByteEntity() ITByteEntity 
+ setByteEntity(ITByteEntity)
+ getDescription() String
+ setDescription(String)
+ getOwner() String
+ setOwner(String)
}
class ITByteEntity
<<interface>> ITByteEntity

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
* Entidades

```mermaid
classDiagram
direction LR
class ITModel {
<<interface>>
} 

class ITEntity{
<<interface>>
}
class ITByteBaseModel {
<<interface>>
}
class ITFileBaseModel {
<<interface>>
}
class ITByteModel{
<<interface>>
}
class ITFileModel{
<<interface>>
}
class ITImportModel {
<<interface>>
}
class ITReportItemModel~M extends ITModel~{
<<interface>>
}
class ITReportModel~M extends ITReportItemModel~ {
<<interface>>
}

TByteModel ..|> ITByteModel




```
