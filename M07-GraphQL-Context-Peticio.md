# M07 - Context de petició

Tot i que el fitxer s'anomena `m07-Autenticacio.js`, l'exemple actual no implementa autenticació d'usuaris. Mostra com un resolver de `graphql-http` pot rebre la petició HTTP i consultar-ne la IP.

## Execució

```bash
npm install
node m07-Autenticacio.js
```

El servidor publica GraphQL a `http://localhost:4000/graphql`.

## Consulta

```graphql
{
  ip
}
```

El resolver retorna `request.ip`. El fitxer també defineix un middleware de registre d'IP, però no el munta a l'aplicació Express.
