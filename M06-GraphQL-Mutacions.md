# M06 - Mutacions de GraphQL

Els fitxers `m06-Mutacions.js` i `m06-Mutacions2.js` introdueixen les mutacions i els tipus d'entrada GraphQL amb una col·lecció de missatges en memòria.

## Operacions

- `crearMissatge(input: MissatgeEntrada)` crea un missatge.
- `getMissatge(id)` consulta un missatge.
- `actualitzarMissatge(id, input)` substitueix les dades d'un missatge.
- La segona variant afegeix `obtenirMissatges` i retorna el nombre de missatges després de crear-ne un.

## Execució

```bash
npm install
node m06-Mutacions.js
```

El servidor escolta al port 4000. Crea un missatge:

```graphql
mutation {
  crearMissatge(input: {
    autor: "Sergi"
    contingut: "Primer missatge"
  }) {
    id
    autor
    contingut
  }
}
```

La segona variant es pot executar amb `node m06-Mutacions2.js`. Com que les dades són en memòria, els missatges desapareixen en aturar el servidor.
