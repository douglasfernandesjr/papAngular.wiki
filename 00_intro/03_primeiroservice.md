# Primeiro Serviço!

Para referência a branch utilizada é a [**topicos/t3/p4**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t3/p4).

Vamos criar nosso primeiro _service_. Um _service_ é uma classe definida para ser utilizada através de injeção de dependência, responsáveis principalmente por interação externas. (Faça o Ajax aqui)

Vamos utilizar uma API externa para listagem paises pela língua materna. 

[https://restcountries.eu](https://restcountries.eu)

Certifique-se de estar dentro da pasta _`src\app\paises`_ do projeto.

`ng generate service pesquisaPaises`

Vamos fazer as seguintes alteraçoes:

1. Criar o serviço _pesquisaPaises_.
2. Importar no _PaisesModule_ o _HttpClientModule_, para permitir o uso do serviço _HttpClient_ no pesquisa Paises.
3. Alterar o layout no _paises-list.component.html_.
4. Alterar o _paises-list.component.ts_ para utilizar o _pesquisaPaises_.

A branch com as alteraçoes é a [**topicos/t4/p1**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t4/p1).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t3/p4...topicos/t4/p1).

## Criando uma pesquisa aberta.

Aqui vamos utilizar o [RxJS](https://www.learnrxjs.io/) para criar uma pesquisa do tipo _autocomplete_, para pesquisar os paises por continente.

Os nomes devem ser usando em inglês:
- Africa.
- Europe.
- Asia.
- Americas.
- Oceania

Vamos fazer as seguintes alteraçoes:

1. Criar uma nova classe para modelar o retorno da api: `ng g class restCountryApiModel`.
2. Importar no _PaisesModule_ o ReactiveFormsModule, para permitir o uso do _FormControl_ para manipular dados.
3. Alterar o _pesquisaPaises_ para adicionar a nova pesquisa.
4. Alterar o layout no _paises-list.component.html_.
5. Alterar o _paises-list.component.ts_ para utilizar o novo metodo do _pesquisaPaises_. Será necessário assinar um fluxo de dados gerado através do _FormControl_, para interagir com o campo constantemente.

**Importante**: é utilizada um _catchError_ evitar que o fluxo de dados morra, a api utilizada retorna 404 quando não existem dados, qualquer erro não tratado desfaz o fluxo de dados.

A branch com as alteraçoes é a [**topicos/t4/p2**](https://github.com/douglasfernandesjr/papAngular/tree/topicos/t4/p2).

Para ver as alteraçoes veja o [DIFF das alteraçoes](https://github.com/douglasfernandesjr/papAngular/compare/topicos/t4/p1...topicos/t4/p2).