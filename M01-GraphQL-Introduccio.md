# M01 - Introducció a GraphQL

Els primers exemples defineixen una consulta GraphQL mínima i, a continuació, serveixen una pàgina de client que crida el servidor amb `fetch`.

## Fitxers

- `m01-ConsultaBasica.js`: servidor amb el camp `salutacions`.
- `m02-ConsultaBasicaServidor.js`: afegeix el servei de fitxers estàtics.
- `m02-ConsultaBasicaClient.html` i `m02-ConsultaBasicaClient.js`: client de navegador.

## Execució

```bash
npm install
node m01-ConsultaBasica.js
```

El servidor escolta al port 4000 i publica GraphQL a `/graphql`. Envia una consulta amb curl:

```bash
curl -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ salutacions }"}'
```

La resposta conté el camp `salutacions`. Per provar el client de navegador, atura el servidor actual i executa `node m02-ConsultaBasicaServidor.js`; obre després `http://localhost:4000/m02-ConsultaBasicaClient.html`.

Els exemples utilitzen `graphql-http`, que no incorpora GraphiQL.
