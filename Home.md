## Central de Erros

### Objetivo
O objetivo do projeto é criar uma API para fazer o gerenciamento de erros de uma aplicação.

### Contextualização
Em projetos modernos é cada vez mais comum o uso de arquiteturas
baseadas em serviços ou microsserviços. Nestes ambientes complexos,
erros podem surgir em diferentes camadas da aplicação (backend,
frontend, mobile, desktop) e mesmo em serviços distintos. Desta forma,
é muito importante que os desenvolvedores possam centralizar todos os
registros de erros em um local, de onde podem monitorar e tomar
decisões mais acertadas. Neste projeto vamos implementar um sistema
para centralizar registros de erros de aplicações.

### Requisitos técnicos obrigatórios
Para o projeto se faz necessário usar os conhecimentos repassados
durante o AceleraDev, portanto tem alguns requisitos solicitados:
* Criar endpoints para serem usados pelo frontend da aplicação;
* Criar um endpoint que será usado para gravar os logs de erro em um banco de dados relacional;
* A API deve ser segura, permitindo acesso apenas com um token de autenticação válido;

### Definições do sistema
![Captura de tela de 2020-05-11 23-12-36](https://user-images.githubusercontent.com/45111422/81630820-f1f9f580-93dc-11ea-98ad-a4510d5eead6.png)

