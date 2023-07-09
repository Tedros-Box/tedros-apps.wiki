

# Sobre

A arquitetura do sistema Tedros foi desenhada para dar suporte a aplicações de domínio, uma aplicação de domínio basicamente é desenhada para administrar somente o seu business core, por exemplo a aplicação 'Produtos e Estoque' possui módulos, views, entidades e serviços relacionados somente a produtos, entrada/saída de produtos no estoque de uma empresa. As entidades de funcionário responsável, empresa e centro de custo é importado da aplicação 'Pessoas e Empresas' cujo o contexto de domínio é gerenciar informações sobre os mais variados tipos de pessoas e empresas.

O desenvolvimento de uma aplicação segue uma estrutura logica e bem definida de projetos, pacotes e classes. Estes podem ser gerados através de archetypes maven que agilizam a construção de novos projetos, veja em [Configuração](https://github.com/Tedros-Box/tedros-apps/wiki/Configura%C3%A7%C3%A3o) como configurar estes archetypes.

## app-myproject-fx

Este é o projeto da aplicação a ser carregado pelo sistema Tedros.
Uma aplicação é composta por módulos e são eles que aparecem na arvore de navegação do menu e da tela principal.  Um modulo pode conter uma ou mais views de apresentação.

**Tela principal com os aplicativos e seus módulos:**
![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/main_view.png)

**Menu lateral com os aplicativos e seus módulos:**
![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/menu.png)

## Estrutura e organizacão
Usaremos como exemplo o projeto myproject gerado pelo archetype e o alias da aplicação definido no processo de generate foi MPRJ este alias sera visto algumas vezes abaixo.

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_front_pkg_clss.png)

- ***com.myproject***, pacote principal da aplicação e contem uma interface, representado pela classe 'MPRJKey.java', com todas as constantes das chaves dos properties de internacionalização.
 - ***com.myproject.module***, pacote com todos os modulos.
 - ***com.myproject.module.project***, pacote do modulo 'Projects' representado pela classe 'ProjectModule.java'
 - ***com.myproject.module.project.model***, pacote com o model view do modulo representado pela classe 'ProjectMV.java'
 - ***com.myproject.start***, pacote com as configurações da aplicação representado pela classe 'AppStart.java'
 - ***src/main/resources***, contem os arquivos properties de internacionalização com labels, textos, descrição e nomes em português e outro em inglês.

### Inicialização de uma aplicação
```mermaid
flowchart
Lgn[User Login]
F1[TedrosContext searches for ITApplication types marked with the TApplication annotation]
F3[TAppContext checks if user has authorization in the app]
F5[TAppContext executes the start method]
F4[TAppContext adds internationalization properties in TLanguage]
F2[TedrosAppManager builds the TAppContext]
F6[TAppContext adds the app process list to TedrosProcessManager]
F7[TAppContext loads the modules]
Lgn-->F1-->F2-->F3-->C{Authorized?}
C-->|Yes| F4-->F5-->F6-->F7
C-->|No| End[End]
```
#### Configurando a aplicação
Uma aplicação pode conter um ou mais módulos. A classe deve herdar de **ITApplication** e deve ser configurado com **@TApplication**
```java
@TApplication(name=MPRJKey.APP_MY_APP, 
	module = {	
		@TModule(type=ProjectModule.class, 
			name=MPRJKey.MODULE_MY_APP, 
			menu=MPRJKey.MENU_MY_APP, 
			description=MPRJKey.MODULE_DESC_MY_APP)
	}, packageName = "com.myproject", 
	universalUniqueIdentifier=TConstant.UUI)
@TResourceBundle(resourceName={"MPRJ"})
@TSecurity(id=DomainApp.MNEMONIC, 
	appName = MPRJKey.APP_MY_APP, 
	allowedAccesses=TAuthorizationType.APP_ACCESS)
public class AppStart implements ITApplication {

	@Override
	public void start() {
		// Runs at startup
	}

	@Override
	public void stop() {
		// Executed on exit and logout
	}
}
```
- ***@TApplication***, (obrigatório) configura a aplicação e os módulos.
- ***@TResourceBundle***,  (opcional) configura os properties de internacionalização
- ***@TSecurity***, (opcional) configura uma politica de autorização

#### Configurando um modulo
Um modulo pode conter uma ou mais views. A classe deve herdar de **TModule** e deve ser configurado com **@TView**

```java
@TView(items = { 
	@TItem(title = MPRJKey.MY_APP_MY_VIEW, 
		modelView=ProjectMV.class, model=Project.class)
})
@TSecurity(id=DomainApp.MYPROJECT_MODULE_ID, 
	appName = MPRJKey.APP_MY_APP, moduleName = MPRJKey.MODULE_MY_APP, 
	allowedAccesses=TAuthorizationType.MODULE_ACCESS)
public class ProjectModule extends TModule {

}
```
- ***@TView***, (obrigatório) configura as views do modulo
- ***@TSecurity***, (opcional) configura uma politica de autorização para o modulo.

#### Configurando uma view
Antes de entrar nos detalhes de configuração precisamos entender a arquitetura e o pattern MVVP (Model-View-View-Presenter)
```mermaid
erDiagram
PRESENTER  ||--|{  MODEL  : contains
MODEL  ||--|{  VIEW  : update
VIEW  ||--|{  MODEL  : bind
VIEW  }|--|{  PRESENTER  : uses
```
Parece complicado, mas não é, este pattern nos permite:

 1. Criar e alterar uma view através do presenter
 2. Criar e alrerar comportamentos na view através do presenter
 3. Criar e atualizar um formulário na view a partir do model
 4. Atualizar os campos do model através de binds com os componentes do formulário na view

**Como exemplo usaremos o model view ProjectMV.java**
```java
@TEjbService(serviceName = IProjectController.JNDI_NAME, model=Project.class)
@TListViewPresenter(
	page=@TPage(serviceName = IProjectController.JNDI_NAME, query = 
			@TQuery(entity=Project.class, condition= {
				@TCondition(field = "name", operator=TCompareOp.LIKE, label=TUsualKey.NAME)},
				orderBy= {@TOrder(label = TUsualKey.NAME, field = "name")}
			),showSearch=true, showOrderBy=true),
	presenter=@TPresenter(
		decorator=@TDecorator(viewTitle=MPRJKey.MY_APP_MY_VIEW),
		behavior=@TBehavior(runNewActionAfterSave=false)))
@TSecurity(id=DomainApp.MYPROJECT_FORM_ID, appName = MPRJKey.APP_MY_APP,
	moduleName = MPRJKey.MODULE_MY_APP, viewName = MPRJKey.MY_APP_MY_VIEW,
	allowedAccesses={TAuthorizationType.VIEW_ACCESS, TAuthorizationType.EDIT, 
					TAuthorizationType.SAVE, TAuthorizationType.DELETE, TAuthorizationType.NEW})
public class ProjectMV extends TEntityModelView<Project> {

	@TLabel(text=TUsualKey.NAME)
	@TTextField(maxLength=120, required = true, 
	node=@TNode(requestFocus=true, parse = true) )
	private SimpleStringProperty name;
	
	@TLabel(text=TUsualKey.DESCRIPTION)
	@TTextAreaField(maxLength=1024, wrapText=true, prefRowCount=4)
	private SimpleStringProperty description;
	
	public ProjectMV(Project entity) {
		super(entity);
		super.formatToString("%s", name);
	}
}
```
O framework Tedros fornece uma serie de componentes que nos permite configurar a view e o formulario para edicão de uma entidade de persistencia. 

1. Criamos o model view 'ProjectMV.java' estendendo de TEntityModelView.java informando a entidade que sera usada: 
```java 
public class ProjectMV extends TEntityModelView<Project>
```
2.  Criamos os campos que deverá ser exibida na tela, estes devem ser os mesmos da entidade Project.java, isto é, com o mesmo nome porem com os tipos correspondentes em Property do Java Fx, exemplo: para um tipo String da entidade usamos o SimpleStringProperty no model view, veja a tabela **Model View, tipos compatíveis**

Por exemplo na entidade Project.java temos:
```java
@Column(length=120, nullable = false)
private String name;
	
@Column(length=1024)
private String description;
```
E na classe ProjectMV.java teremos:
```java
private SimpleStringProperty name;
	
private SimpleStringProperty description;
```
Observe que mantemos o mesmo nome dos campos e o campo id não foi informado pois já se encontra declarado na super classe TEntityModelView porem nada impede de ser redeclarado novamente se precisarmos exibi-lo no formulário.

#### Model View, tipos compatíveis
| JavaFx Property | Java Types |
|--|--|
| SimpleObjectProperty | Object.class | 
| SimpleStringProperty | String.class, Character.class, Long.class, Integer.class, Double.class, BigDecimal.class, BigInteger.class | 
| SimpleDoubleProperty | Double.class, BigDecimal.class | 
| SimpleBooleanProperty | Boolean.class, String.class | 
| SimpleIntegerProperty | Integer.class | 
| SimpleLongProperty | Long.class | 
| SimpleFloatProperty | Float.class | 
| TSimpleFileProperty | ITFileEntity.class, ITFileModel.class | 
| ITObservableList | List.class, ArrayList.class | 
| TSimpleObservableList | List.class, ArrayList.class | 
| ObservableList | List.class, ArrayList.class | 		
| ObservableSet | Set.class, HashSet.class | 
| ObservableMap | Map.class, HashMap.class | 
| SimpleListProperty | List.class, ArrayList.class | 		
| SimpleSetProperty | Set.class, HashSet.class | 
| SimpleMapProperty | Map.class, HashMap.class |

3. Depois de criado os campos no model view podemos declarar os componentes e os labels.
```java
	@TLabel(text=TUsualKey.NAME)
	@TTextField(maxLength=120, required = true, 
	node=@TNode(requestFocus=true, parse = true) )
	private SimpleStringProperty name;
	
	@TLabel(text=TUsualKey.DESCRIPTION)
	@TTextAreaField(maxLength=1024, wrapText=true, prefRowCount=4)
	private SimpleStringProperty description;
```
4. Para configurar a view declaramos o seu presenter na classe model view, neste caso optamos por uma view que lista, filtra e pagina as entidades cadastradas.
```java
@TListViewPresenter(
	page=@TPage(serviceName = IProjectController.JNDI_NAME, query = 
			@TQuery(entity=Project.class, condition= {
				@TCondition(field = "name", operator=TCompareOp.LIKE, label=TUsualKey.NAME)},
				orderBy= {@TOrder(label = TUsualKey.NAME, field = "name")}
			),showSearch=true, showOrderBy=true),
	presenter=@TPresenter(
		decorator=@TDecorator(viewTitle=MPRJKey.MY_APP_MY_VIEW),
		behavior=@TBehavior(runNewActionAfterSave=false)))
```
5. Precisamos agora configurar o servico Ejb responsavel pela entidade.
```java
@TEjbService(serviceName = IProjectController.JNDI_NAME, model=Project.class)
```
6. E opcionalmente configuramos as politicas de autorização para a view.
```java
@TSecurity(id=DomainApp.MYPROJECT_FORM_ID, appName = MPRJKey.APP_MY_APP,
	moduleName = MPRJKey.MODULE_MY_APP, viewName = MPRJKey.MY_APP_MY_VIEW,
	allowedAccesses={TAuthorizationType.VIEW_ACCESS, TAuthorizationType.EDIT, 
					TAuthorizationType.SAVE, TAuthorizationType.DELETE, TAuthorizationType.NEW})
```


### Outros exemplos

 - [Componentes  básico de formulário](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/control/model/BasicControlMV.java)
 - [Componentes avançados de formulário](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/control/model/AdvancedControlMV.java)
 - [Componentes para seleção de arquivos, imagens e pastas](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/control/model/FileControlMV.java)
 - [Componentes para leitura, formatação e exibição de campos no formulário](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/control/model/ReaderControlMV.java)
 - [Componentes Web e para edição de HTML](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/control/model/WebControlMV.java)
 - [Customizando uma ação da view, exemplo: Salvar, Novo, Remover](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/entity/model/CustomActionMV.java)
 - [Customizando o layout da view](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/entity/model/CustomDecoratorMV.java)
 - [Acessar e configurar os componentes do formulário depois de construído](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/entity/model/SettingSampleMV.java)
 - [Configurando uma view para pesquisa e paginação de entidades](https://github.com/Tedros-Box/tedros-apps/blob/master/app-samples/app-samples-fx/src/main/java/org/tedros/samples/module/entity/model/PageSearchMV.java)

**Exemplo programático para criação de view :**
```java
public class TUserSettingsPane extends StackPane {

	public TUserSettingsPane() {
		// 1) The model, note: TUser is an ITEntity
		TUser usr = TedrosContext.getLoggedUser();
		// 2) The model view, please note: here are the form and view settings
		TUserSettingModelView umv = new TUserSettingModelView(usr);
		ObservableList l = FXCollections.observableArrayList(umv);
		// 3) The View, note: we instantiate it but who decorates and behaves it is the
		// presenter in it.
		TDynaView<TUserSettingModelView> v = new TDynaView<>(TUserSettingModelView.class, l, false);
		v.tLoad();
		v.setMinHeight(420);
		super.getChildren().add(v);
	}
}
```
**Vamos dar uma olhada agora no model view**
```java
@TForm(header=ToolsKey.SECURITY_USER_FORM_NAME)
@TPresenter(type=TDynaPresenter.class, 
			decorator=@TDecorator(type = TUserSettingDecorator.class, 
			buildModesRadioButton=false, saveButtonText=TFxKey.BUTTON_APPLY ),
			behavior=@TBehavior(type=TUserSettingBehavior.class, saveOnlyChangedModels=false))
@TEjbService(model=TUser.class, serviceName = TUserController.JNDI_NAME)
public class TUserSettingModelView extends TEntityModelView<TUser> {

	@TLabel(text=TUsualKey.NAME, font=@TFont(size=10))
	@TTextField(maxLength=100, required=true)
	private SimpleStringProperty name;
	
	
	@TLabel(text=TUsualKey.LOGIN, font=@TFont(size=10))
	@TTextField(maxLength=100, required=true)
	private SimpleStringProperty login;
	
	@TLabel(text=TUsualKey.PASSWORD, font=@TFont(size=10))
	@TPasswordField(required=true,
		node=@TNode(
			focusedProperty=@TReadOnlyBooleanProperty(
				observableValue=@TObservableValue(
						addListener=TEncriptPasswordChangeListener.class), 
				parse = true), 
		parse = true))
	private SimpleStringProperty password;
	
	@TLabel(text = "#{tedros.profile}", font=@TFont(size=10))
	@TShowField(fields=@TField(name="name"))
	private SimpleObjectProperty<TProfile> activeProfile;

	@TLabel(text = "#{tedros.language}", font=@TFont(size=10))
	@TVRadioGroup(radio= {@TRadio(text = "English", userData = "en"),
			@TRadio(text = "Português", userData = "pt")})
	private SimpleStringProperty language;
	
	private SimpleStringProperty lastPassword;
	
	public TUserSettingModelView(TUser entity) {
		super(entity);
		copyPassword();
		language.setValue(TedrosContext.getLocale().getLanguage());
	}

	private void copyPassword() {
		if(password!=null && password.getValue()!=null)
			lastPassword.setValue(password.getValue());
	}
	
	@Override
	public void reload(TUser model) {
		super.reload(model);
		copyPassword();
		language.setValue(TedrosContext.getLocale().getLanguage());
	}
}
```

### Diagramas
```mermaid
classDiagram
direction LR
class  ITModel  {<<interface>>}
class  ITEntity{<<interface>>}
class  TEntity{Long id}
class  ITModelView~M extends  ITModel~{
<<interface>>
getModel()  M
reload(M model)
}
class  ITEntityModelView~E extends  ITEntity~{
getEntity()  E
getId()  SimpleLongProperty
setId(SimpleLongProperty id)
}
class  TModelView~M extends  ITModel~{
M model
}
class  TEntityModelView~E extends  ITEntity~{
SimpleLongProperty id
}
class  ITView~P extends  ITPresenter~{
<<interface>>
gettPresenter()  P
}
class  ITPresenter~V extends  ITView~{
<<interface>>
gettView()  V
}
class  TPresenter~V extends  ITView~{
V view
}

class  TView~P extends  ITPresenter~{
P presenter
}
class  ITModelViewPresenter{<<interface>>}
class  ITDynaView~M extends  TModelView~{<<interface>>}
class  ITDynaPresenter~M extends  TModelView~{<<interface>>}
class  ITGroupPresenter~V extends  ITView~{<<interface>>}
class TDynaView~M extends  TModelView~
class TDynaGroupView~M extends  TModelView~
class TDynaPresenter~M extends  TModelView~
class TGroupPresenter
  
ITEntity--|>ITModel
TEntity..|>ITEntity
TModelView..|>ITModelView
TEntityModelView--|>TModelView
TEntityModelView..|>ITEntityModelView
  
ITGroupPresenter--|>ITPresenter
ITGroupPresenter--|>ITModelViewPresenter
ITDynaPresenter--|>ITModelViewPresenter
TPresenter..|>ITPresenter
TDynaPresenter--|>TPresenter
TDynaPresenter..|>ITDynaPresenter
TGroupPresenter..|>ITGroupPresenter
TView--|>StackPane
TView..|>ITView
TDynaView--|>TView
TDynaView..|>ITDynaView
TDynaGroupView--|>TDynaView
```

