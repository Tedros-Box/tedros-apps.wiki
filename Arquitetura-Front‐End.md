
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

 1. Criar e alterar uma view apartir do presenter
 2. Criar e alrerar comportamentos na view apartir do presenter
 3. Criar e atualizar um formulário na view a partir do model
 4. Atualizar os campos do model através de binds com os componentes do formulário na view

**Vamos ver como exemplo a criação da view usada para mostrar o usuário logado no sistema:**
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


#### Diagrama de classe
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

