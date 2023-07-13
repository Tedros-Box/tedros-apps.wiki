# Sobre

As tecnologias e padrões de arquitetura utilizadas nesta camada procura seguir as melhores praticas no desenvolvimento de softwares corporativos.

O desenvolvimento segue uma estrutura logica e bem definida de projetos, pacotes e classes. Estes podem ser gerados através de archetypes maven que agilizam a construção de novos projetos, veja em [Configuração](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-1-%E2%80%90-Configura%C3%A7%C3%A3o) como configurar estes archetypes.

* Exemplo de estrutura de projeto gerado através do archetype:

![Estrutura de projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project2.png)

* Projetos da camada servidor (Back-end):

![Estrutura de projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_back.png)

## Estrutura e Organização

Para melhor entendimento, reusabilidade e separação de responsabilidades o back-end dos aplicativos é composto por 4 projetos, são eles:

- ***app-myproject-model***: Contem todas as entidades de persistência. [Exemplo](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-model/src/main/java/org/tedros/stock)
- ***app-myproject-ejb-client***: Contem todas as interfaces remotas de acesso a camada de serviços a ser consumido pelo front-end (Tedros ou Web) e por serviços de outros aplicativos. [Exemplo](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-ejb-client/src/main/java/org/tedros/stock/ejb)
- ***app-myproject-ejb***: Contem a implementação das interfaces remotas e das camadas de serviço, negocio, persistência, agendadores e outros. [Exemplo](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-ejb/src/main/java/org/tedros/stock/server)
- ***app-myproject-ejb-ear***: Contem a configuração e o arquivo ear. [Exemplo](https://github.com/Tedros-Box/tedros-apps/tree/master/app-stock/app-stock-ejb-ear)

Cada aplicativo é empacotado em seu próprio modulo Java EE "ear".

### app-myproject-model.

Alem das entidades este contem um domínio com o nome das tabelas, do schema e outro com os identificadores de contexto (views, forms e modules) a qual serão usados pelo front-end e back-end para identificar as politicas de autorização definidas aos perfis dos usuários.

Exemplo de classe com os identificadores de contexto:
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
**Todas as entidades de persistência ou do tipo Value Object  devem herdar de ITModel.**

***Value Object mais comum:***
- ***ITImportModel***, usado por componentes de importação de arquivos. [Exemplo](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-model/src/main/java/org/tedros/extension/model/CountryImport.java)
- ***TReportModel***, model usado em report views. [Exemplo](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-model/src/main/java/org/tedros/extension/report/model/PlaceReportModel.java)
- ***TChartModel***, usado por componentes para gerar gráficos.
- ***TFileModel***, usado por componentes de seleção de arquivos.

***As entidades de persistência podem e devem herdar, de acordo com a necessidade:***

- ***TEntity***: Contem os atributos id, lastUpdate, insertDate e orderBy este ultimo utilizado por serviços de procura através de uma instancia de exemplo. 
- ***TVersionEntity***: Herda TEntity e contem o atributo versionNum, deve ser utilizado para verificar a validade da entidade, evita que dois usuários editando a mesma entidade não sobreponha a alteração um do outro.
- ***TReceptiveEntity***: Herda TVersionEntity e contem uma serie de atributos para identificar a entidade de outro aplicativo que gerou e contem referencia a esta, mais utilizado por componentes do front-end.

### app-myproject-ejb-client.

As interfaces remotas são pontos de acesso aos controladores de serviços do back-end.

- ***ITEjbController***, ponto de acesso sem necessidade de autorização, contem os principais serviços CRUD. 
- ***ITEjbSecureController***, ponto de acesso com necessidade de autorização, contem os principais serviços CRUD. [Exemplo](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb-client/src/main/java/org/tedros/sample/ejb/controller/ISaleController.java)
- ***ITEjbChartController***, ponto de acesso com necessidade de autorização, contem serviço para processar e retornar dados para geração de gráficos. 
- ***ITEjbImportController***, ponto de acesso com necessidade de autorização, contem serviços para importação de arquivos csv e excel. [Exemplo](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb-client/src/main/java/org/tedros/extension/ejb/controller/ICountryImportController.java)
 - ***ITEjbReportController***, ponto de acesso com necessidade de autorização, contem serviço para processar e retornar dados para geração de relatórios. Exemplo de [Interface](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb-client/src/main/java/org/tedros/extension/ejb/controller/IPlaceReportController.java) e [Implementação](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb/src/main/java/org/tedros/extension/server/ejb/controller/PlaceReportController.java)

### app-myproject-ejb

Este projeto esta dividido em dois contextos:
- **ejb**: Contem todos os beans ejb, stateless, statefull, timer, producer e outros.
-  **cdi**: Contem cdi beans que não são ejb.

***Camada de controle, ejb beans não transacionais***

- ***TEjbController*** implementa ITEjbController
- ***TSecureEjbController*** implementa ITSecureEjbController, Exemplo de [CONTROLLER usando SERVICE genérico](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/controller/ProductPriceController.java) e [CONTROLLER usando SERVICE especializado](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/controller/SaleController.java)
- ***TEjbImportController*** implementa ITEjbImportController. [Exemplo](https://github.com/Tedros-Box/tedros-apps/blob/master/app-extensions/app-extensions-ejb/src/main/java/org/tedros/extension/server/ejb/controller/CountryImportController.java)
- 

***Camada de serviços, ejb beans transacionais.***
- ***TEjbService***, contem os principais serviços CRUD. Exemplo de [SERVICE genérico](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/service/SmplsService.java) e [SERVICE especializado](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/ejb/service/SaleService.java).
- ***TEjbImportService***, importa arquivos csv e excel.

***Camada de negocio.***

- ***TGenericBO***, cdi bean com servicos CRUD, estenda esta classe somente em caso de especialização ou sobrecarregamento de algum método caso contrario utilize o bean genérico de escopo @Dependent gerado pelo archtype. Exemplo de [BO genérico](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/cdi/bo/SmplsBO.java) e [BO especializado](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/cdi/bo/SaleBO.java)

- ***TImportFileEntityBO***, cdi bean que importa arquivos csv e excel.

***Camada de persistência***

- ***TGenericEAO***, cdi bean com todos os métodos de persistência.
[Exemplo de EAO genérico.](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-ejb/src/main/java/org/tedros/sample/server/cdi/eao/SmplsEAO.java)

