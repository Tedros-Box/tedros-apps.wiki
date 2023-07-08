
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

![enter image description here](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_front_pkg_clss.png)

 - ***com.myproject.module***, pacote com todos os modulos.
 - ***com.myproject.module.project***, pacote do modulo 'Projects' representado pela classe 'ProjectModule.java'
 - ***com.myproject.module.project.model***, pacote com o model view do modulo representado pela classe' ProjectMV.java'
 - ***com.myproject.start***, pacote com as configurações da aplicação representado pela classes 'AppStart.java'
 - ***src/main/resources***, contem os arquivos properties de internacionalização com labels, textos, descrição e nomes em português e outro em inglês.

 


