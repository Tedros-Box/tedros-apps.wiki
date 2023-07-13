# About

The technologies and architecture standards used in this layer seek to follow the best practices in the development of corporate software.

Development follows a logical and well-defined structure of projects, packages and classes. These can be generated through maven archetypes that streamline the construction of new projects, see [Configure](https://github.com/Tedros-Box/tedros-apps/wiki/%5BEn%5D-1-%E2%80%90-Configure) how to configure these archetypes.

* Example of project structure generated through archetype:

![Project Structure](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project2.png)

* Server layer projects (Back-end):

![Project Structure](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_back.png)

## Structure and Organization

For better understanding, reusability and separation of responsibilities, the back-end of the applications is composed of 4 projects, they are:

- ***app-myproject-model***: Contains all persistence entities. [Example](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-model/src/main/java/org/tedros/stock)
- ***app-myproject-ejb-client***: Contains all remote access interfaces to the services layer to be consumed by the front-end (Tedros or Web) and by other application services. [Example](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-ejb-client/src/main/java/org/tedros/stock/ejb)
- ***app-myproject-ejb***: Contains the implementation of remote interfaces and layers of service, business, persistence, schedulers and others. [Example](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-ejb/src/main/java/org/tedros/stock/server)
- ***app-myproject-ejb-ear***: Contains the configuration and ear file. [Example](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-ejb-ear)

Each application is packaged in its own Java EE "ear" module.

### app-myproject-model.

In addition to the entities, this contains a domain with the names of the tables, the schema and another with the context identifiers (views, forms and modules) which will be used by the front-end and back-end to identify the authorization policies defined for the profiles of users.

Example class with context identifiers:
```java
public interface DomainApp {

static final String SEPARATOR = "_";
static final String VIEW = "VIEW";
static final String MODULE = "MODULE";
static final String FORM = "FORM";

static final String MY_ENTITY = "MY_ENTITY";
static final String SEP = SEPARATOR;

static final String MNEMONIC = "TMP_";

static final String MY_ENTITY_MODULE_ID = MNEMONIC + SEP + MY_ENTITY + SEP + MODULE;
static final String MY_ENTITY_FORM_ID = MNEMONIC + SEP + MY_ENTITY + SEP + FORM;
static final String MY_ENTITY_VIEW_ID = MNEMONIC + SEP + MY_ENTITY + SEP + VIEW;
}
```
**All persistence or Value Object entities must inherit from ITModel.**

***Most common Value Object:***
- ***ITImportModel***, used by file import components. [Example](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-model/src/main/java/org/tedros/extension/model/CountryImport.java)
- ***TReportModel***, model used in report views. [Example](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-model/src/main/java/org/tedros/extension/report/model/PlaceReportModel.java)
- ***TChartModel***, used by components to generate charts.
- ***TFileModel***, used by file selection components.

***Persistence entities can and should inherit, as needed:***

- ***TEntity***: Contains the id, lastUpdate, insertDate and orderBy attributes, the latter used by search services through an example instance.
- ***TVersionEntity***: Inherits TEntity and contains the versionNum attribute, it must be used to check the validity of the entity, it prevents two users editing the same entity from overlapping each other's changes.
- ***TReceptiveEntity***: Inherits TVersionEntity and contains a series of attributes to identify the entity of another application that generated it and contains a reference to it, most used by front-end components.

### app-myproject-ejb-client.

Remote interfaces are access points to back-end service controllers.

- ***ITEjbController***, access point without the need for authorization, contains the main CRUD services.
- ***ITEjbSecureController***, access point requiring authorization, contains the main CRUD services. [Example](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb-client/src/main/java/org/tedros/sample/ejb/controller/ISaleController.java)
- ***ITEjbChartController***, access point requiring authorization, contains service to process and return data for chart generation.
- ***ITEjbImportController***, access point so requiring authorization, contains services for importing csv and excel files. [Example](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb-client/src/main/java/org/tedros/extension/ejb/controller/ICountryImportController.java)
  - ***ITEjbReportController***, access point requiring authorization, contains service to process and return data for report generation. Example of [Interface](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb-client/src/main/java/org/tedros/extension/ejb/controller/IPlaceReportController.java) and [Implementation](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb/src/main/java/org/tedros/extension/server/ejb/controller/PlaceReportController.java)

### app-myproject-ejb

This project is divided into two contexts:
- **ejb**: Contains all ejb beans, stateless, statefull, timer, producer and others.
- **cdi**: Contains non-ejb cdi beans.

***Control layer, non-transactional ejb beans***

- ***TEjbController*** implements ITEjbController
- ***TSecureEjbController*** implements ITSecureEjbController, Example [CONTROLLER using generic SERVICE](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/controller/ProductPriceController.java) and [CONTROLLER using specialized SERVICE](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/controller/SaleController.java)
- ***TEjbImportController*** implements ITEjbImportController. [Example](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb/src/main/java/org/tedros/extension/server/ejb/controller/CountryImportController.java)
-

***Services layer, transactional ejb beans.***
- ***TEjbService***, contains the main CRUD services. Example of [Generic SERVICE](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/service/SmplsService.java) and [Specialized SERVICE](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/service/SaleService.java).
- ***TEjbImportService***, import csv and excel files.

***Business layer.***

- ***TGenericBO***, cdi bean with CRUD services, extend this class only in case of specialization or overloading of some method otherwise use the generic bean of scope @Dependent generated by archtype. Example of [Generic BO](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/cdi/bo/SmplsBO.java) and [Specialized BO](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/cdi/bo/SaleBO.java)

- ***TImportFileEntityBO***, cdi bean that imports csv and excel files.

***Persistence layer***

- ***TGenericEAO***, cdi bean with all persistence methods.
[Generic EAO example.](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/cdi/eao/SmplsEAO.java)