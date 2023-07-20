
# Sobre
A internacionalização ou i18n é um processo de preparação de um aplicativo para suportar vários dados linguísticos. O Tedros foi preparado para o Inglês e o Português.


# Linguística
O suporte a i18n linguístico no sistema Tedros é realizado por arquivos de resources (.properties) devidamente identificados ```baseName_language```, exemplo: ```appName_en.properties``` e ```appName_pt.properties```
Estes arquivos, um em português e outro em inglês devem ter um nome único em todo o sistema, ao criarmos um projeto através do archetype estes dois arquivos serão nomeados com o alias da aplicação, em nosso [exemplo](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-1-%E2%80%90-Configura%C3%A7%C3%A3o#criar-projeto-de-aplica%C3%A7%C3%A3o) definimos a propriedade  **b5_app_mnemonic** com  ```MYPRJ``` gerando assim os seguintes arquivos em ```src\main\resources```: 
- **MYPRJ_en.properties** 
```
app.MyPrj=My First Project
menu.MyPrj=Management
module.MyPrj=Projects
module.desc.MyPrj=Change this for your module description.
MyPrj.my.view=Edit Project
```
- **MYPRJ_pt.properties**
```
app.MyPrj=Meu primeiro projeto
menu.MyPrj=Gerenciamento
module.MyPrj=Projetos
module.desc.MyPrj=Altere com a descrição do modulo.
MyPrj.my.view=Editar Projeto
```

E no pacote ```com.myproject``` encontra-se a interface ```MYPRJKey.java``` com as constantes  dessas chaves para serem usadas na aplicação:
```java
public interface MYPRJKey {
	static final String APP_MY_APP = "#{app.MyPrj}";
	static final String MENU_MY_APP = "#{menu.MyPrj}";
	static final String MODULE_DESC_MY_APP = "#{module.desc.MyPrj}";
	static final String MODULE_MY_APP = "#{module.MyPrj}";
	static final String MY_APP_MY_VIEW = "#{MyPrj.my.view}";
}
```

Como exemplo podemos ver a utilização destas constantes em ```ProjectModule.java```:

```java
@TView(items = { 
	@TItem(title = MYPRJKey.MY_APP_MY_VIEW, 
			modelView=ProjectMV.class, model=Project.class)})
@TSecurity(id=DomainApp.PROJECT_MODULE_ID, 
appName = MYPRJKey.APP_MY_APP, 
moduleName = MYPRJKey.MODULE_MY_APP, 
allowedAccesses=TAuthorizationType.MODULE_ACCESS)
public class ProjectModule extends TModule {

}
```
## Registrar resource 
Para que os resources criados sejam identificados e usados pelo sistema temos que registrar seu baseName.

```java
...
@TResourceBundle(resourceName={"MYPRJ"})
public class AppStart implements ITApplication
...
```
## Uso da Tag #{...}

A Tag ```#{ }``` informa ao sistema que aquela String possui uma referencia i18n e que deve ser recuperado de acordo com o ```Locale ``` setado na sessão do usuário. 

Exemplos de uso:
- **Simples**
```java
@TLabel(text="#{label.name}")
@TTextField(maxLength=25)
private SimpleStringProperty name;
```
Este exemplo mostra uma forma simples de uso que é digitando a chave do Label desejado a ser exibido, porem não recomendo esta abordagem por ser muito trabalhoso durante o desenvolvimento e posteriormente na manutenção do mesmo, procure usar sempre as constantes definidas na interface criada para este proposito, em nosso projeto de exemplo é a classe ```MYPRJKey.java``` . Mas temos um outro porem, não existe nenhuma constante para a chave ```label.name ``` nesta classe, podemos ate criar mas não será preciso pois como o Label "Nome" em português ou "Name" em inglês é muito usual podemos encontra-lo na classe ```org.tedros.fx.TUsualKey.java``` , sendo assim ```@TLabel(text=TUsualKey.NAME)``` seria o mais indicado. 

**Observação**: *Antes de criar um Label ou uma mensagem verifique se esta já não existe, consulte a tabela* [Chaves do sistema](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-6-%E2%80%90-Internacionaliza%C3%A7%C3%A3o#chaves-do-sistema)

- **Misto**
```java
@TLabel(text="#{label.date.time} / 24hrs")
@TDatePickerField(dateFormat=DateTimeFormatBuilder.class)
private SimpleObjectProperty<Date> date;

```
É possível como podemos ver neste exemplo o uso misto de tags com textos alfanuméricos, também é possível fazer referencia a uma ou mais tags com outros textos na mesma string.

## Recuperando valor de chave programaticamente

Para recuperar um valor (texto, mensagem, Label) a partir de uma chave programaticamente usamos a classe ```org.tedros.core.TLanguage``` , exemplo:

```java
new Label(TLanguage.getInstance().getString("#{label.name}"));
// better
new Label(TLanguage.getInstance().getString(TUsualKey.NAME));
// format
new Text(TLanguage.getInstance().getFormatedString(TFxKey.MESSAGE_FILE_MAX_SIZE, maxFileSize));
```

# Chaves do sistema

| Classe | .properties | Descrição |
|--|--|--|
| ```org.tedros.fx.TUsualKey``` | ```TUsual_en``` ```TUsual_pt```  | Contem diversos Labels usuais |
| ```org.tedros.fx.TFxKey``` | ```TFx_en``` ```TFx_pt``` | Contem Label, Button e Messages do sistema |
| ```org.tedros.extension.ExtKey``` | ```TExt_en``` ```TExt_pt```  | Contem descrição dos módulos e Views do ```app-extension-fx``` |
| ```org.tedros.extension.LocatKey``` | ```AppLocationLang_en``` ```AppLocationLang_pt```  | Contem descrição dos módulos e Views de Localização agregado ao```app-extension-fx```|
| ```org.tedros.person.PersonKeys```  | ```TPerson_en``` ```TPerson_pt```  | Contem descrição dos módulos e Views do ```app-person-fx``` |
| ```org.tedros.stock.STCKKey```  | ```STCK_en``` ```STCK_pt```  | Contem descrição dos módulos e Views do ```app-stock-fx``` |
| ```org.tedros.services.ServKey```  | ```TServ_en``` ```TServ_pt```  | Contem descrição dos módulos e Views do ```app-services-fx``` |

## Key builder

Para ajudar no processo de criação da interface com as constantes:

1. Crie os dois arquivos de resource em ```src\main\resources``` conforme especificado acima com todas as chaves e valores, uma boa pratica é identificar todos os textos, Labels e mensagens necessários para a aplicação antes de começar a desenvolver os módulos e as Views.
2. Execute a classe ```main.LanguageKeysBuilder```
3. Digite somente o baseName do resource desejado, por exemplo para gerar as constantes do resource```MYPRJ_en.properties```, digite somente ```MYPRJ```.
```cmd
Enter the resource name without locale:
MYPRJ
```
Observação: Adicione o projeto no Classpath antes de executar a classe senão o seguinte erro será gerado ```Can't find bundle for base name MYPRJ, locale en```

4. Copie as constantes criadas:
```cmd
Enter the resource name without locale: 
MYPRJ
static final String APP_MYPRJ = "#{app.MyPrj}";
static final String MENU_MYPRJ = "#{menu.MyPrj}";
static final String MODULE_DESC_MYPRJ = "#{module.desc.MyPrj}";
static final String MODULE_MYPRJ = "#{module.MyPrj}";
static final String MYPRJ_MY_VIEW = "#{MyPrj.my.view}";
```
5. Cole as constantes na interface:
```java
public interface MYPRJKey {

	static final String APP_MY_APP = "#{app.MyPrj}";
	static final String MENU_MY_APP = "#{menu.MyPrj}";
	static final String MODULE_DESC_MY_APP = "#{module.desc.MyPrj}";
	static final String MODULE_MY_APP = "#{module.MyPrj}";
	static final String MY_APP_MY_VIEW = "#{MyPrj.my.view}";
}
```
