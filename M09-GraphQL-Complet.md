# M09 - GraphQL complet

`m09-GraphQL_Complet.js` presenta una API CRUD d'alumnes amb consultes i mutacions. Les dades es mantenen en un array en memòria.

## Execució

```bash
npm install
node m09-GraphQL_Complet.js
```

El servidor escolta al port 4000.

## Consultes

```graphql
{
  obtenirAlumnes {
    codi
    nom
  }
}
```

```graphql
{
  obtenirAlumne(codi: "2") {
    codi
    nom
  }
}
```

## Mutacions

```graphql
mutation {
  afegirAlumne(nom: "PERE") {
    codi
    nom
  }
}
```

```graphql
mutation {
  modificarAlumne(codi: "3", nom: "MARIA") {
    codi
    nom
  }
}
```

El servidor també defineix la mutació `esborrarAlumne(codi)`. L'altra implementació del mòdul, amb lògica separada en fitxers, es descriu a [M09 - GraphQL modular](M09-GraphQL-Modular).
