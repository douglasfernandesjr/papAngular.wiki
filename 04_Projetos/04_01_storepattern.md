# Corrigindo os Testes Unitários

A branch que vamos usar como base é a branch [**topicos/t11/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t11p1).

Vamos usar um exemplo simples para demonstrar o uso do BehaviorSubject do rxjs, e do conceito do StorePattern.

Para referência, segue um link [falando sobre Store Pattern](https://georgebyte.com/state-management-in-angular-with-observable-store-services)

E um exemplo de classe store padrão para utilizar como base : [store.ts](https://gist.github.com/douglasfernandesjr/14e5bbea27182b5b3b7fc3bcd2666e01). 

## Criando o boloStoreService.

Certifique-se de estar dentro da pasta _`src\app\bolo`_ do projeto.

digite o comando: 

`ng g s boloStore` ou `ng generate service boloStore`

Para completar o boloStoreService, a atualizar o boloListComponent para usá-lo, aplique as seguintes alterações.

- `bolo-store.service.ts` [DIFF](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t11/p1...topicos/t11/p2#diff-5b5ca19328450e4d09ab210936a6021d)
- `bolo-list.component.html` [DIFF](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t11/p1...topicos/t11/p2#diff-cb7895fe43ceda45e33501ab882b5bad)
- `bolo-list.component.ts` [DIFF](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t11/p1...topicos/t11/p2#diff-7e9a74dcec66de596e6d99b1b56df79d)

Branch Final: [**topicos/t11/p2**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t11/p2) 
Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t11/p1...topicos/t11/p2)