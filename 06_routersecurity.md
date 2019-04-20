# Security Forms

Para referência a branch utilizada é a [**topicos/t6/p3**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t6/p3).

Vamos criar uma área interna restrita por uma página de login.

Certifique-se de estar dentro da pasta _`src\app\`_ do projeto, e execute os seguintes comandos para criar os arquivos necessários.

```
ng g m admin --routing
cd admin
ng g c login
ng g c dashboard 
ng g s AdminGuard
ng g s Auth
```

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t6/p1...topicos/t7/p1).

As seguintes alterações foram feitas:
1. Adicione o código necessário no _auth.service.ts_.
2. Adicione o código necessário no _admin-guard.service_.
3. Importe o _FormsModule_ no _admin.module.ts_.
4. Configure o router no _admin-routing.module.ts_.
5. Atualize o _.html_ e _.ts_ do _DashboardComponent_.
6. Atualize o _.html_ e _.ts_ do _LoginComponent_.

Fora do módulo de cadastro
1. Adicione o novo link `<a routerLink="/adm" routerLinkActive="active">Adm</a>` no _pag-layout.component.html_.
2. Adicione o novo path `{ path: 'adm', loadChildren: './admin/admin.module#AdminModule' },` no _app-routing.module.ts_.

A branch com as alteraçoes é a [**topicos/t7/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t7/p1).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t6/p3...topicos/t7/p1).

