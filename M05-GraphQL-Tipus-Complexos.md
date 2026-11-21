# M05 - Tipus complexos de GraphQL

`m05-Tipus.js` defineix un tipus d'objecte `DauAleatori`. A més del camp `numCares`, exposa els camps calculats `tirarUnCop` i `tirarDiversosCops`.

## Execució

```bash
npm install
node m05-Tipus.js
```

El servidor publica GraphQL a `http://localhost:4000/graphql`.

## Consulta d'exemple

```graphql
{
  obtenirDau {
    numCares
    tirarUnCop
    tirarDiversosCops(numTirades: 3)
  }
}
```

Els camps del tipus GraphQL es resolen a partir de les propietats i mètodes de la instància `DauAleatori`. Si no s'indica el nombre de cares, l'exemple fa servir sis.
