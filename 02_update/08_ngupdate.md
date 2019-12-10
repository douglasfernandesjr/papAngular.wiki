# Atualizando o Angular para a Versão 8.

Quando este tutorial foi criado foi utilizada a versão 7, mas a versão atual é a 8.

Aproveitando isso, a proposta desta etapa é demonstrar como é simples a atualização de versão do angular.

A branch que vamos usar como base é a branch [**topicos/t9/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t9/p1).

Para fazer a atualização do core do Angular e do cli, use:

`ng update @angular/cli @angular/core`

Para ver as alterações veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t9/p1...topicos/t9/p2).

Para fazer a atualização do Angular Material

`ng update @angular/cdk @angular/material`

Para ver as alterações veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t9/p2...topicos/t9/p3).


E para finalizar, o npm faz uma auditoria das seus dependências, através do comando `npm audit`. Esta auditoria indica pacotes que precisam ser atualizados por questão de seguranças. Para aplicar as alterações execute:

`npm audit fix`

Para ver as alterações veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t9/p3...topicos/t9/p4).
