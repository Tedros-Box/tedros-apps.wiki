# Sobre

A arquitetura do sistema Tedros foi desenhada para dar suporte a aplicações de domínio, uma aplicação de domínio basicamente é desenhada para administrar somente o seu business core, por exemplo a aplicação 'Produtos e Estoque' possui módulos, views, entidades e serviços relacionados somente a produtos, entrada/saída de produtos no estoque de uma empresa. As entidades de funcionário responsável, empresa e centro de custo é importado da aplicação 'Pessoas e Empresas' cujo o contexto de domínio é gerenciar informações sobre os mais variados tipos de pessoas e empresas.

O desenvolvimento de uma aplicação segue uma estrutura logica e bem definida de projetos, pacotes e classes. Estes podem ser gerados através de archetypes maven que agilizam a construção de novos projetos, veja em [Configuração](https://github.com/Tedros-Box/tedros-apps/wiki/Configura%C3%A7%C3%A3o) como configurar estes archetypes.

* Exemplo de estrutura de projeto gerado atraves do archetype:

![Estrutura de projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_imp_project2.png)

* Projetos da camada cliente (Front-end):

![Estrutura de projetos](https://github.com/Tedros-Box/tedros-apps/blob/master/printscreen/app_project_front.png)

