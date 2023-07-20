# About
Internationalization or i18n is a process of preparing an application to support various linguistic data. Tedros has been prepared for English and Portuguese.


# Linguistics
Linguistic i18n support in the Tedros system is performed by resource files (.properties) duly identified ```baseName_language```, example: ```appName_en.properties``` and ```appName_pt.properties```
These files, one in Portuguese and one in English, must have a unique name throughout the system, when we create a project through archetype these two files will be named with the application alias, in our [example](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-1-%E2%80%90-Configure%C3%A7%C3%A3o#create-application-project%C3%A7%C3%A3o) we define the **b5_app_mnemonic** property with ```MYPRJ``` thus generating the following files in ```src\main\resources```:
- **MYPRJ_en.properties**
```
app.MyPrj=My First Project
menu.MyPrj=Management
module.MyPrj=Projects
module.desc.MyPrj=Change this for your module description.
MyPrj.my.view=Edit Project
```
- **MYPRJ_en.properties**
```
app.MyPrj=My First Project
menu.MyPrj=Management
module.MyPrj=Projects
module.desc.MyPrj=Change with module description.
MyPrj.my.view=Edit Project
```

And the ```com.myproject``` package contains the ```MYPRJKey.java``` interface with the constants of these keys to be used in the application:
```java
public interface MYPRJKey {
	static final String APP_MY_APP = "#{app.MyPrj}";
	static final String MENU_MY_APP = "#{menu.MyPrj}";
	static final String MODULE_DESC_MY_APP = "#{module.desc.MyPrj}";
	static final String MODULE_MY_APP = "#{module.MyPrj}";
	static final String MY_APP_MY_VIEW = "#{MyPrj.my.view}";
}
```

As an example we can see the use of these constants in ```ProjectModule.java```:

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
## Register resource
In order for the created resources to be identified and used by the system, we have to register their baseName.

```java
...
@TResourceBundle(resourceName={"MYPRJ"})
public class AppStart implements ITApplication
...
```
## Tag Usage #{...}

The ```#{ }``` Tag informs the system that that String has an i18n reference and that it must be retrieved according to the ```Locale ``` set in the user's session.

Usage examples:
- **Simple**
```java
@TLabel(text="#{label.name}")
@TTextField(maxLength=25)
private SimpleStringProperty name;
```
This example shows a simple way of using it, which is typing the key of the desired Label to be displayed, however I do not recommend this approach as it is very laborious during development and later in maintaining it, always try to use the constants defined in the interface created for this By the way, in our example project it is the ```MYPRJKey.java``` class. But we have another one, however, there is no constant for the key ```label.name ``` in this class, we can even create it but it won't be necessary because as the Label "Nome" in Portuguese or "Name" in English is very usual we can find it in the class ```org.tedros.fx.TUsualKey.java``` , so ```@TLabel(text=TUsualKey.NAME)``` would be the most suitable.

**Note**: *Before creating a Label or a message make sure it doesn't already exist, check the table* [System Keys](https://github.com/Tedros-Box/tedros-apps/wiki/%5BPT%5D-6-%E2%80%90-Internationalizes%C3%A7%C3%A3o#system-keys)

- **Mixed**
```java
@TLabel(text="#{label.date.time} / 24hrs")
@TDatePickerField(dateFormat=DateTimeFormatBuilder.class)
private SimpleObjectProperty<Date> date;

```
It is possible, as we can see in this example, the mixed use of tags with alphanumeric texts, it is also possible to refer to one or more tags with other texts in the same string.

## Retrieving key value programmatically

To retrieve a value (text, message, Label) from a key programmatically we use the class ```org.tedros.core.TLanguage``` , example:

```java
new Label(TLanguage.getInstance().getString("#{label.name}"));
// better
new Label(TLanguage.getInstance().getString(TUsualKey.NAME));
// format
new Text(TLanguage.getInstance().getFormatedString(TFxKey.MESSAGE_FILE_MAX_SIZE, maxFileSize));
```

# system keys

| Class | .properties | Description |
|--|--|--|
| ```org.tedros.fx.TUsualKey``` | ```TUsual_en``` ```TUsual_en``` | Contains several usual Labels |
| ```org.tedros.fx.TFxKey``` | ```TFx_en``` ```TFx_en``` | Contains Label, Button and System Messages |
| ```org.tedros.extension.ExtKey``` | ```TExt_en``` ```TExt_en``` | Contains description of modules and views of ```app-extension-fx``` |
| ```org.tedros.extension.LocatKey``` | ```AppLocationLang_en``` ```AppLocationLang_en``` | Contains description that of modules and Location Views added to ```app-extension-fx```|
| ```org.tedros.person.PersonKeys``` | ```TPerson_en``` ```TPerson_en``` | Contains description of modules and views of ```app-person-fx``` |
| ```org.tedros.stock.STCKKey``` | ```STCK_en``` ```STCK_en``` | Contains description of modules and views of ```app-stock-fx``` |
| ```org.tedros.services.ServKey``` | ```TServ_en``` ```TServ_en``` | Contains description of modules and views of ```app-services-fx``` |

## Keybuilder

To help with the process of creating the interface with constants:

1. Create the two resource files in ```src\main\resources``` as specified above with all keys and values, good practice is to identify all texts, Labels and messages needed by the application before starting to develop modules and views.
2. Run the ```main.LanguageKeysBuilder``` class
3. Just type the baseName of the desired resource, for example to generate constants for the resource ```MYPRJ_en.properties```, just type ```MYPRJ```.
```cmd
Enter the resource name without locale:
MYPRJ
```
Note: Add the project to the Classpath before running the class otherwise the following error will be generated ```Can't find bundle for base name MYPRJ, locale en```

4. Copy the created constants:
```cmd
Enter the resource name without locale:
MYPRJ
static final String APP_MYPRJ = "#{app.MyPrj}";
static final String MENU_MYPRJ = "#{menu.MyPrj}";
static final String MODULE_DESC_MYPRJ = "#{module.desc.MyPrj}";
static final String MODULE_MYPRJ = "#{module.MyPrj}";
static final String MYPRJ_MY_VIEW = "#{MyPrj.my.view}";
```
5. Paste the constants into the interface:
```java
public interface MYPRJKey {
	static final String APP_MY_APP = "#{app.MyPrj}";
	static final String MENU_MY_APP = "#{menu.MyPrj}";
	static final String MODULE_DESC_MY_APP = "#{module.desc.MyPrj}";
	static final String MODULE_MY_APP = "#{module.MyPrj}";
	static final String MY_APP_MY_VIEW = "#{MyPrj.my.view}";
}
```