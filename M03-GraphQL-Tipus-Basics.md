# M03 - Tipus bàsics de GraphQL

`m03-TipusBasics.js` defineix camps de consulta que retornen un `String`, un `Float` i una llista d'enters.

## Execució

```bash
npm install
node m03-TipusBasics.js
```

El servidor publica GraphQL a `http://localhost:4000/graphql`.

## Consulta d'exemple

```graphql
{
  citaDelDia
  aleatori
  llencem3copsUnDau
}
```

`aleatori` és un `Float!`, per tant sempre ha de retornar un valor no nul. `llencem3copsUnDau` retorna tres valors entre 1 i 6. Les respostes canvien entre peticions perquè els resolvers generen valors aleatoris.
