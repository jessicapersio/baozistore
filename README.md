# Baozi Store

Trabalho da disciplina de Desenvolvimento Web Back-End da UNINTER.

A ideia é uma API para uma lojinha que vende baozi (pão chinês recheado). Dá para cadastrar clientes e produtos e registrar pedidos, onde um cliente compra uma quantidade de um produto.

Fiz em Java com Spring Boot e Spring Data JPA, usando o banco H2 para não precisar instalar nada. Os testes foram feitos no Postman.

## O que tem no projeto

São três entidades: Cliente, Produto e Pedido. O pedido fica ligado ao cliente e ao produto pelo id de cada um.

O código está separado em três pacotes:
- `model` com as entidades
- `repository` com o acesso ao banco
- `controller` com os endpoints

## Endpoints

Cada entidade tem as mesmas quatro operações (troque `clientes` por `produtos` ou `pedidos`):

- `POST /clientes` cadastra
- `GET /clientes` lista todos
- `GET /clientes/{id}` busca um pelo id
- `DELETE /clientes/{id}` apaga

Para criar um pedido, basta mandar o id do cliente e do produto:

```json
{ "cliente": { "id": 1 }, "produto": { "id": 1 }, "quantidade": 6 }
```

## Para rodar

Importar no Eclipse como projeto Maven e executar a classe `BaozistoreApplication`. A API sobe na porta 8081.
