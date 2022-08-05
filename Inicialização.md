# Projeto tedros-startup

Apos criado o projeto myproject pelo archetype vamos agora iniciar o banco de dados o servidor de aplicações e o sistema Tedros Box.

# Importando o projeto na IDE.

- No eclipse: _File > Import_

![Import](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp.png)

- Selecione os projetos gerados através do archetype, neste exemplo o myproject.

![Import](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp2.png)

# Sobre os Projetos

![Projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_imp3.png)

* myproject, este é o parent project o agrupador com as propriedades globais.
* server-application, projeto maven configurado com o plugin [Cargo](https://codehaus-cargo.github.io/cargo/Home.html) para download, deploy, inicialização e parada do servidor de aplicações.
* startup-database, projeto com o banco de dados [H2 Java Sql Database](https://www.h2database.com/html/main.html) e os artefatos necessarios para configurar a base de dados.
* startup-tedros-box, projeto com a classe principal de inicializacão do sistema Tedros-Box.

# Configurando o banco de dados
- Execute a classe `TedrosData.java` responsavel em criar a estrutura de diretorio onde sera gerado os arquivos do banco de dados. Por default o servidor de aplicacões esta configurado para iniciar o banco de dados neste diretorio.

![TedrosData](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/startup_db1.png)

