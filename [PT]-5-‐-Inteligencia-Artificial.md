# Sobre

Podemos comparar este momento da popularizacão da inteligencia artificial com o inicio da internet nos anos 90, estamos no inicio de um caminho sem volta e com muitas oportunidades.
Com a ajuda da inteligencia artificial é possível agregar muito valor a um sistema que consiga disponibilizar funcionalidades que forneça a esta formas de atender as necessidades de um usuário, isto nos leva a uma nova forma de pensar como um sistema deve ser desenhado. O Tedros por sua vez foi desenhado para esta realidade, fornecendo ferramentas para total interação com o sistema.

# Pré-requisitos

Para utilizar todas as funcionalidades de integração com a inteligencia artificial é preciso abrir uma conta no site da [OpenAi](https://openai.com/), opcão Sign up e gerar uma API Key.

**Importante**: Estes serviços disponibilizados **são pagos**, ou seja toda e qualquer utilização da inteligencia artificial feita através do sistema Tedros sera cobrado na sua conta da OpenAi no final de cada mês. O valor a ser cobrado vai depender da utilizacão, porem ainda assim compensa o investimento pois os valores não são altos, por exemplo no chat é **cobrado $0.003 a cada 1.000 tokens para a pergunta e $0.004 a cada 1.000 tokens da respota,** Você pode pensar em tokens como pedaços de palavras, onde 1.000 tokens são cerca de 750 palavras.
 Você pode consultar a sua utilização e o valor a ser cobrado acessando a sua conta na OpenAi. **Os desenvolvedores podem solicitar um período de 3 meses grátis para testar e ajustar seu produto.**

Com a API Key em mãos acesse o sistema Tedros e em **Preferencias** configure as propriedades:
- **OPENAI_KEY**, no campo ***Valor*** cole a ***API Key*** e salve.
- **AI_ENABLED**, no campo ***Valor*** digite ***true*** e salve.


# Teros AI
 
 O sistema Tedros possui uma interface chamada Teros para integracao com a inteligencia artificial da OpenAi que pode ser usado tanto na camada de front-end quanto na de back-end. 
 No front-end temos um chat localizado ao lado da barra de navegação que se integra a inteligencia artificial diretamente sem passar pelo back-end e foi desenhado para interagir com o sistema através de funções que falaremos logo a seguir.  E para aproveitar da melhor forma possível os serviços da OpenAi foi criado o modulo Teros que fornece as views listadas abaixo e que são requisitadas ao back-end, isto é, a integração com os serviços da OpenAi é realizada nesta camada e toda interação pode ser salva. 
- Criar imagem, utilizando o modelo Dall-e da OpenAi fornece um prompt para que o usuario descreva a imagem que deseja ser criada e tambem a quantidade de variacoes.
- Faça Perguntas, fornece uma conclusão prevista para uma pergunta do usuário que pode ajustar os parâmetros assertividade da resposta.
- Chat, este chat não interage com o sistema mas permite ao usuário criar e salvar todas as conversas.

## Funções

Para que a inteligencia artificial possa interagir com o sistema precisamos criar funções bem detalhadas para que ela possa saber o que pode fazer no sistema de acordo com o contexto da conversa que ela esta tendo com o usuário. Para isso basta criarmos uma classe que estenda de ```org.tedros.ai.function.TFunction<T>```  onde o parâmetro genérico ```<T>``` deve ser o tipo do objeto ao qual a inteligencia artificial devera passar como parâmetro de entrada na nossa  função. Utilize a classe ```org.tedros.ai.function.model.Empty``` para funções que não precise de nenhuma informação adicional.

*Assinatura do construtor:*
```java
public TFunction(String name, String description, Class<T> model, Function<T, Object> callback)
```
- **name**, nome da funcão, procure usar underscore "_" para separar as palavras, procure nomes sugestivos e curtos
- **description**, uma breve descrição porem bem contextualizada 
- **model**, o tipo que a inteligencia terá que retornar para a funcão.
- **callback**, a implementação da função que sera chamada pela inteligencia artificial.

### Função sem parâmetro de entrada

Exemplo de uma função sem parâmetro de entrada, isto é,  esta função não precisa de nenhuma informação adicional por parte da inteligencia artificial. a inteligencia artificial irá chamar esta função que retorna uma lista de produtos com preço cadastrados no sistema quando o usuário perguntar qualquer coisa relacionado a preço de produtos.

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
Repare que nesta linha:
```java 
res.getValue().forEach(p-> lst.add(new Price(p)));
```
Criamos um objeto do tipo ```Price``` ao invés de enviarmos a entidade ```ProductPrice``` que contem muitas informações que 
não auxiliarão na tomada de decisão da inteligencia artificial e que só acarretará em mais custos na conta do cliente, procure sempre criar modelos enxutos e com os nomes dos campos bem sugestivos, por exemplo: 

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
### Função com parâmetro de entrada

Vamos ver agora um exemplo de função que recebe um objeto como parâmetro de entrada criado pela inteligencia artificial. Este tipo de função deve ser implementado visualizando os possíveis contextos de conversa entre o usuário e a inteligencia artificial, ajuda muito saber quais são as outras funções existentes e seus retornos pois quanto mais próxima for as descrições destas ou dos campos de entrada  e saída mais assertiva e rápida sera a resposta da inteligencia artificial.

Vamos usar como exemplo a função que cria novas notificações de e-mail para uma ou mais pessoas, 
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