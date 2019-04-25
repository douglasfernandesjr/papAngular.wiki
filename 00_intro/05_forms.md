# Forms!

Para referência a branch utilizada é a [**topicos/t5/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t5/p1).

Vamos criar um formulário simples, com alguns campos e regras de validação simples.

## Template Driven Forms

_Template Driven Forms_ é o modelo de formulário aonde as regras de validação são adicionadas no proprio html.

Para criar o formulário:
1. Adicionar a referência do [bootstrap](https://getbootstrap.com/) para melhorar layout, no arquivo _app.component.css_.
2. Dentro de `src\app` vamos criar um novo modulo aonde vamos colocar nossos formulários:
   -  `ng g m cadastros` 
   - Adicione a referência para o _FormsModule_ no _CadastrosModule_
3. Dentro da pasta do módulo criado:
   -  `ng g class cadastroModel` 
   -  `ng g c templateDrive` 
4. Crie o modelo padrão no _template-drive.component.ts_.
5. Adicione o html do formulário no _template-drive.component.html_.
6. Defina o _TemplateDriveComponent_ no _exports_ do _CadastrosModule_.
7. Importe o _CadastrosModule_ no _AppModule_.
8. Adicione um novo item de router no _app-routing.module.ts_.
9. Adicione a html da nova página no _pag-layout.component.html_.

A branch com as alteraçoes é a [**topicos/t6/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t6/p1).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t5/p1...topicos/t6/p1).

## Model Driven Forms

Para referência a branch utilizada é a [**topicos/t6/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t6/p1).

_Model Driven Forms_ é o modelo de formulário aonde as regras de validação são adicionadas dentro de um modelo feito através do [FormBuilder](https://angular.io/api/forms/FormBuilder).

Para criar o formulário:
1. Adicione a referência para o _ReactiveFormsModule_ no _CadastrosModule_
3. Dentro da pasta do módulo cadastros:
   -  `ng g c modelDrive` 
4. Defina o código padrão no _model-drive.component.ts_.
5. Adicione o html do formulário no _model-drive.component.html_.
6. Defina o ModelDriveComponent no _exports_ do _CadastrosModule_.
8. Adicione um novo item de router no _app-routing.module.ts_.
9. Adicione a html da nova página no _pag-layout.component.html_.

A branch com as alteraçoes é a [**topicos/t6/p2**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t6/p2).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t6/p1...topicos/t6/p2).

## Validador Async

Para referência a branch utilizada é a [**topicos/t6/p2**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t6/p2).

É possível criar validadores assíncronos, para criar validações que precisam de confirmação externa. Vamos criar um validador de CPF.

Um validador Assíncrono tem o seguinte retorno: __Observable<{ [key: string]: any } | null>__
- __{ [key: string]: any } => { 'cep': true }__: indica que que está inválido.
- __null__ : indica que o campo está válido 

Para criar o Validador:
1. Adicione a referência para o _HttpClientModule_ no _CadastrosModule_
3. Dentro da pasta do módulo cadastros:
   -  `ng g s customValidators` 
4. Defina o código do campo CEP no _model-drive.component.ts_.
5. Adicione o html do formulário no _model-drive.component.html_.
5. Adicione novo html do formulário no _model-drive.component.html_.

A branch com as alteraçoes é a [**topicos/t6/p3**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t6/p3).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t6/p2...topicos/t6/p3).