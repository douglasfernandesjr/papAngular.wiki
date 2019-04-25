# Começando com Angular Material.

A branch que vamos usar como base é a branch [**topicos/t7/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t7/p1).

O que vamos fazer: Configurar o Angular Material, e usar a estrutura de [schematics](https://material.angular.io/guide/schematics) para deixar criar um menu no padrão materail, para substituir nosso `pagLayout`.

Navegue para dentro da pasta  _`src\app\`_, e execute os seguintes comando:

`ng add @angular/material`

Para as opção de configuraçoes:
1. Indigo/Pink ( Escolha do tema de layout.)
2. Y ( Configuração do HammerJS)
3. Y ( Configuração do _Angular Material Animations_)

`ng generate @angular/material:material-nav --name menuPagLayout`


Após a criação do novo componente vamos, adicionar o menu e o router-outlet para ele, e substituir o antigo pagLayout


A branch com as alteraçoes é a [**topicos/t8/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t8/p1).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t7/p1...topicos/t8/p1).
