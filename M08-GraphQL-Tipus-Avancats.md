# M08 - Tipus avançats de GraphQL

`m08-TipusAvançats.js` construeix l'esquema mitjançant les classes de la biblioteca GraphQL (`GraphQLObjectType` i `GraphQLSchema`) en lloc de descriure'l amb `buildSchema`.

L'exemple defineix un tipus `Usuari`, una consulta `usuari(id)` i una base de dades d'exemple en memòria amb els identificadors `a` i `b`.

## Execució

```bash
npm install
node m08-TipusAvançats.js
```

El servidor publica GraphQL a `http://localhost:4000/graphql`.

## Consulta

```graphql
{
  usuari(id: "a") {
    id
    nom
  }
}
```
