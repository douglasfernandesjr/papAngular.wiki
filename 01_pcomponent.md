# Primeiro Component !

Para referência a branch utilizada é a **topicos/t2/p1**.

Vamos criar o nosso primeiro componente, uma listagem de bolos. Todo código precisar estar dentro da pasta _`src\app`_.

Dentro da pasta do projeto digite:

`cd src/app`

Vamos criar uma pasta para deixar organizado:

`mkdir bolo`

depois

`cd bolo`

E vamos criar o primeiro _component_

`ng generate component boloList` OU `ng g c boloList`

O resultado está na branch **topicos/t2/p2**.

Para mais informações sobre `ng generate` [acesse a documentação oficinal](https://github.com/angular/angular-cli/wiki/generate)

### BoloListComponent

Para referência a branch utilizada é a **topicos/t2/p2**.

Vamos olhar as alteraçoes que foram feitas no projeto.

1. Criação da pasta para o component `bolo-list`
2. Criação dos arquivos do component
   _ bolo-list.component.css
   _ bolo-list.component.html
   _ bolo-list.component.spec.ts
   _ bolo-list.component.ts
3. Alteração do `app.module.ts`, para adicionar a declaração do component
```
 declarations: [
    AppComponent,
    BoloListComponent *Linha nova!!!*
  ],
```


