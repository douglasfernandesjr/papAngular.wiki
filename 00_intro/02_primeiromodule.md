# Primeiro Modulo !

Para referência a branch utilizada é a [**topicos/t3/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t3/p1).

Vamos criar nosso primeiro _module_. Um _module_ é um agrupador lógico de funcionalidades como componentes e serviços

Certifique-se de estar dentro da pasta _`src\app`_ do projeto.

### Criando o módulo 

`ng generate module paises` OU  `ng g m paises`


### Usando o modulo

Para referência a branch utilizada é a [**topicos/t3/p2**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t3/p2).



Vamos adicionar no módulo dois componentes, e uma classe para modela um país.

Certifique-se de estar dentro da pasta _`src\app\paises`_ do projeto.

```
ng g class pais
ng g c paisesList
ng g c paisDisplay
```

A branch com as alteraçoes é a [**topicos/t3/p3**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t3/p3).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t3/p2...topicos/t3/p3)

Agora que temos os componentes criados, precisamos exibido. Para isso fazemos as as seguintes alterações
1. Alterar o _PaisesModule_ para exportar o _ListaPaisesComponent_.
2. Alterar o _AppModule_ para importar o _PaisesModule_.
3. Alterar o _app.component.html_ para exibir o `<app-paises-list></app-paises-list>`

A branch com as alteraçoes é a [**topicos/t3/p4**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t3/p4).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t3/p3...topicos/t3/p4)