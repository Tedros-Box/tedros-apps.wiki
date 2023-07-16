# About

We can compare this moment of the popularization of artificial intelligence with the beginning of the internet in the 90s, we are at the beginning of a path of no return and with many opportunities.
With the help of artificial intelligence it is possible to add a lot of value to a system that can provide functionalities that provide ways of meeting the needs of a user, this leads us to a new way of thinking about how a system should be designed. Tedros, in turn, was designed for this reality, providing tools for total interaction with the system.

# Prerequisites

To use all the functionalities of integration with the artificial intelligence it is necessary to open an account on the website of [OpenAi](https://openai.com/), option ***Sign up*** and generate an ***API Key .***

**Important**: These services **are paid**, that is, any and all use of the artificial intelligence made through the Tedros system will be charged to your OpenAi account at the end of each month. The amount to be charged will depend on the use, but it is still worth the investment because the amounts are not high, for example in the chat ** $0.003 is charged for every 1,000 tokens for the question and $0.004 for every 1,000 tokens for the answer,** You can think of tokens as chunks of words, where 1000 tokens is about 750 words.
  You can consult your usage and the amount to be charged by accessing your OpenAi account. **Developers can request a free 3-month period to test and tweak their product.**

With the API Key in hand, access the Tedros system and in **Preferences** configure the properties:
- **OPENAI_KEY**, in the ***Value*** field, paste the ***API Key*** and save.
- **AI_ENABLED**, in the ***Value*** field type ***true*** and save.


# Teros AI
 
  The Tedros system has an interface called Teros for integration with OpenAi's artificial intelligence that can be used in both the front-end and back-end layers.
  On the front-end we have a chat located next to the navigation bar that integrates the artificial intelligence directly without going through the back-end and was designed to interact with the system through functions that we will talk about shortly. And to make the best possible use of OpenAi services, the Teros module was created, which provides the views listed below and which are requested from the back-end, that is, the integration with OpenAi services is carried out in this layer and every interaction can be save.
- **Create Image**, using OpenAi's Dall-e model, provides a prompt for the user to describe the image he wants to be created and also the number of variations.
- **Ask Questions**, provides a predicted conclusion for a user question, the user can adjust parameters to improve the assertiveness of the answer.
- **Chat**, this chat does not interact with the system but allows the user to create and save all conversations.

## Functions

So that the artificial intelligence can interact with the system, we need to provide it with very detailed functions so that it can know what it can do in the system according to the context of the conversation it is having with the user. To do this, just create a class that extends from ```org.tedros.ai.function.TFunction<T>``` where the generic type ```<T>``` must be the object to which the artificial intelligence should pass as an input parameter to the function. Use the ```org.tedros.ai.function.model.Empty``` class for functions that don't need any additional information.

*The Constructor Signature:*
```java
public TFunction(String name, String description, Class<T> model, Function<T, Object> callback)
```
- **name**, function name, try to use underscore "_" to separate words, look for suggestive and short names
- **description**, a brief but well-contextualized description
- **model**, the type of object that the artificial intelligence will have to return to the function.
- **callback**, the implementation of the function that will be called by the artificial intelligence.

### Function without input parameter

A function without an input parameter does not need any additional information from the artificial intelligence. For example, the function below that returns a list of products with prices registered in the system will be called by the artificial intelligence when the user asks anything related to product prices.

```java
public class ListProductPriceAiFunction extends TFunction<Empty> {

	public ListProductPriceAiFunction() {
		super("list_products_price", "Lists all products price", Empty.class, 
			v->{
				ServiceLocator loc = ServiceLocator.getInstance();
				try {
					IProductPriceController serv = loc.lookup(IProductPriceController.JNDI_NAME);
					TResult<List<ProductPrice>> res = serv
						.listAll(TedrosContext.getLoggedUser().getAccessToken(), ProductPrice.class);
					
					if(res.getState().equals(TState.SUCCESS) && !res.getValue().isEmpty()) {
						List<Price> lst = new ArrayList<>();
						res.getValue().forEach(p-> lst.add(new Price(p)));
						return new Response("The products price list", lst);
					}
				} catch (NamingException e) {
					e.printStackTrace();
				}finally {
					loc.close();
				}
				
				return new Response("No data found");
		});
	}
}
```
Notice that in this line:
```java
res.getValue().forEach(p-> lst.add(new Price(p)));
```
We create an object of type ```Price``` instead of sending the entity ```ProductPrice``` which contains a lot of information that
will not help in the artificial intelligence decision-making and that will only result in more costs in the customer's account, always try to create lean models and with very suggestive field names, for example:

```java
public class Price {
	
	private String productCode;
	private String product;
	private String legalPerson;
	private String costCenter;
	private BigDecimal price;
	
	public Price(ProductPrice pp) {
		this.productCode = pp.getProduct().getCode();
		this.product = pp.getProduct().getName();
		this.legalPerson = pp.getLegalPerson().toString();
		this.costCenter = pp.getCostCenter().toString();
		this.price = pp.getUnitPrice();
	}
	// Getters and Setters
}
```
### Function with input parameter

Now let's see an example of a function that receives an object as an input parameter created by the artificial intelligence. This type of function must be implemented by visualizing the possible conversation contexts between the user and the artificial intelligence, it helps a lot to know what other existing functions are and their returns, because the closer the descriptions of these or the input and output fields are, the more assertive and quick will be the response of artificial intelligence.

Let's use as an example the function that creates new email notifications for one or more people,
```java
public class CreateNotificationListFunction extends TFunction<Contents> {

	@SuppressWarnings("unchecked")
	public CreateNotificationListFunction() {
		super("set_notify_list", "Sets a list of notify model in the view '"+ToolsKey.VIEW_NOTIFY+"'", 
			Contents.class, 
			v->{
				//Gets the view descriptor of the currently open view, if any.
				TedrosAppManager mng = TedrosAppManager.getInstance();
				TViewDescriptor vds = mng.getCurrentViewDescriptor();
				
				if(vds!=null && vds.getModel()==TNotify.class) { // Is Notify the current view? 
					// Gets the presenter
					ITView<TDynaPresenter<TNotifyMV>> vw = mng.getCurrentView();
					TDynaPresenter<TNotifyMV> p = vw.gettPresenter();
					
					Platform.runLater(()->{
						ObservableList<TNotifyMV> lst = createNotifyList(v);
						p.getBehavior().loadModelViewList(lst); // loads list in current view
					});
					
				}else{
					Platform.runLater(()->{
						ObservableList<TNotifyMV> lst = createNotifyList(v);
						mng.loadInModule(TNotifyModule.class, lst); //calls the module, opens the view and loads the list
					});
					
				}

				return new Response("The operation was successful, the user can now send or schedule the sending!");
			});
	}

	private static ObservableList<TNotifyMV> createNotifyList(Contents v) {
		ObservableList<TNotifyMV> lst = FXCollections.observableArrayList();
		v.getList().forEach(c->{
			TNotify n = new TNotify();
			n.setSubject(c.getSubject());
			n.setContent(c.getContent());
			n.setTo(c.getTo());
			TNotifyMV mv0 = new TNotifyMV(n);
			lst.add(mv0);
		});
		return lst;
	}
}
```

This function was designed to assist the user when he requests the artificial intelligence to create e-mail notifications. For this we have to inform the artificial intelligence how it should pass this information to our function, let's take a look at the model we created for this purpose.

```java
public class Contents {

	@JsonPropertyDescription("A list of email content")
	private List<Content> list;
	
	public Contents() {
	}
	// Getters and Setters
}
```
This template contains a field with a list of ```Content``` and we use ```@JsonPropertyDescription``` to inform the design of this field.

```java
@JsonClassDescription("The notify model")
public class Content {
	
	@JsonPropertyDescription("The email subject")
	private String subject;

	@JsonPropertyDescription("The destination email address")
	private String to;
	
	@JsonPropertyDescription("The html content")
	private String content;
	
	public Content() {
	}
	//Getters and Setters
}
```

Note that in the ```Content``` class we detail not only the designation of each field, but we also did it for the class with the ```@JsonClassDescription``` annotation, the more details we give the artificial intelligence about the model, the greater it will be your assertiveness.

### Loading

The Tedros system will automatically load all ```TFunction``` subtypes, so we just need to create the class so that it is loaded and ready to be used by the artificial intelligence.

## System Functions
- **get_edited_model**, allows the artificial intelligence to request the model/entity being edited by the user.

```java
return new TFunction<Empty>("get_edited_model", "Returns the entity model being edited by the user, "
		+ "call this to help the user with entered data", 
		Empty.class, 
		v->{
			TViewDescriptor vds = TedrosAppManager.getInstance().getCurrentViewDescriptor();
			ITView ov = TedrosAppManager.getInstance().getCurrentView();
			if(ov!=null) {
				ITDynaPresenter dp = (ITDynaPresenter) ov.gettPresenter();
				ITBehavior b = dp.getBehavior();
				if(b.getModelView()!=null)
					return new Response("Entity model from the view "+vds.getTitle(), b.getModelView().getModel());
			}
			return new Response("No model entities are being edited by the user!");
		});
```
- **get_model**, allows the artificial intelligence to request the model/entity used in a given View.
```java
return new TFunction<CallView>("get_model", 
	"Returns the entity model used in the viewPath, call this to get information about the model. "
	+ "Important: Before calling this, make sure that the viewPath exists, for that call the list_system_views function", 
	CallView.class, 
		v->{
			TViewDescriptor vds = TedrosAppManager.getInstance()
					.getViewDescriptor(v.getViewPath());
			if(vds!=null)
				return vds.getModel();
			return new Response("Entity model not found!");
		});
}
```
- **call_view**, allows the artificial intelligence to ask the system to open a certain View to the user.
```java 
return new TFunction<CallView>("call_view", 
	"Opens a view. Important: Before calling this, make sure the viewPath exists, for that call the function list_system_views", 
	CallView.class, 
		v->{	
			StringBuilder sb = new StringBuilder(v.getViewPath());
			TViewDescriptor vds = TedrosAppManager.getInstance()
					.getViewDescriptor(v.getViewPath());
			if(vds!=null) {
				Platform.runLater(()->{
					TedrosAppManager.getInstance()
					.goToModule(vds.getModuleDescriptor().getType(), vds.getModelView());
				});
				sb.append(" opened successfully!");
			}
			
			if(sb.toString().equals(v.getViewPath()))
				sb.append(" cannot open or does not exist pass the correct view path!");
		return new Response(sb.toString());
});
```
- **list_system_views**, allows the artificial intelligence to request a list with information of all the Views of the applications available in the system. With name, description, user permission, the path needed to open them, the application and module they belong to.
```java
public static TFunction<Empty> listAllViewsFunction() {
	ViewCatalog log = new ViewCatalog();
	TedrosAppManager.getInstance().getAppContexts()
	.forEach(actx->{
		Boolean appAccess = actx.getAppDescriptor().getSecurityDescriptor()!=null
				? TedrosContext.isUserAuthorized(actx.getAppDescriptor().getSecurityDescriptor(), 
						TAuthorizationType.APP_ACCESS)
						: true;
		actx.getModulesContext().forEach(mctx->{
			Boolean modAccess = mctx.getModuleDescriptor().getSecurityDescriptor() != null
					? TedrosContext.isUserAuthorized(mctx.getModuleDescriptor().getSecurityDescriptor(), 
							TAuthorizationType.MODULE_ACCESS)
							: true;
					
			mctx.getModuleDescriptor().getViewDescriptors()
			.forEach(vds->{
				Boolean viwAccess = vds.getSecurityDescriptor()!=null
						?TedrosContext.isUserAuthorized(vds.getSecurityDescriptor(), 
								TAuthorizationType.VIEW_ACCESS)
								: true;
				log.add(mctx.getModuleDescriptor().getApplicationName(), mctx.getModuleDescriptor().getModuleName(), 
						vds.getTitle(), vds.getDescription(), vds.getPath(), appAccess.toString(), modAccess.toString(), viwAccess.toString());
			});
		});
	});
	return new TFunction<Empty>("list_system_views", 
		"Lists all system views, use this to see what the system can do and get a path to open a view", 
		Empty.class, obj->log);
	
}
```

**Input parameter:**

```java
public class ViewCatalog {

	@JsonPropertyDescription("The Tedros system apps menu")
	List<ViewInfo> menu;
	
	// Getters and Setters
}
```

```java
public class ViewInfo {
	
	@JsonPropertyDescription("The application name. An application can have one or more modules")
	private String appName;
	
	@JsonPropertyDescription("The module name. A module can have one or more views")
	private String moduleName;

	@JsonPropertyDescription("The view name")
	private String viewName;
	
	@JsonPropertyDescription("The view description")
	private String viewDescription;
	
	@JsonPropertyDescription("The path to open a view on the Tedros desktop system, do not change it")
	private String viewPath;
	
	@JsonPropertyDescription("Shows whether the user has access to the application")
	private String isUserWithAccessToTheApp;
	
	@JsonPropertyDescription("Shows whether the user has access to the module")
	private String isUserWithAccessToTheModule;
	
	@JsonPropertyDescription("Shows whether the user has access to the view")
	private String isUserWithAccessToTheView;
	
	// Getters and Setters
}
```