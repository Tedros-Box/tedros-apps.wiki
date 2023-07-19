
# Sobre

O sistema Tedros foi desenhado para dar suporte a internacionalização da linguá portuguesa e inglesa. Todos os tipos de textos, mensagens e labels podem ser internacionalizados.
Aconselho como uma boa pratica criar os arquivos de properties com os textos, mensagens e labels antes de começar a construir os módulos e views da aplicação. 

# Arquitetura
Os dois arquivos de properties, um em português e outro em inglês devem ter um nome único em todo o sistema, ao criarmos um projeto através do archetype estes dois arquivos serão nomeados com o alias da aplicação, em nosso [exemplo](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-1-%E2%80%90-Configura%C3%A7%C3%A3o#criar-projeto-de-aplica%C3%A7%C3%A3o) definimos a propriedade  **b5_app_mnemonic** com  ```MYPRJ``` gerando assim os seguintes arquivos em ```src\main\resources```: 
- MYPRJ_en.properties 
```
app.MyPrj=My First Project
menu.MyPrj=Management
module.MyPrj=Projects
module.desc.MyPrj=Change this for your module description.
MyPrj.my.view=Edit Project
```
- MYPRJ_pt.properties:
```
app.MyPrj=My First Project
menu.MyPrj=Gerenciamento
module.MyPrj=Projects
module.desc.MyPrj=Altere com a descricão do modulo.
MyPrj.my.view=Edit Project
```
E no pacote ```com.myproject``` foi criado a interface ```MYPRJKey.java``` com as constantes para o uso dessas chaves onde for preciso na aplicação:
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

# Reusabilidade

Verifique se  o texto, mensagem ou label que deseja já existe, agaixo segue o nome dos arquivos que podes consultar: