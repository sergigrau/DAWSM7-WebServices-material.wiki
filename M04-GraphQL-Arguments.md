# M04 - Arguments de GraphQL

`m04-PassemArguments.js` mostra com declarar i llegir arguments d'una consulta. `numVegades` és obligatori i `numCares` és opcional.

## Execució

```bash
npm install
node m04-PassemArguments.js
```

El servidor escolta al port 4000. Consulta l'endpoint amb una petició POST:

```bash
curl -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"query { tirarDau(numVegades: 4, numCares: 8) }"}'
```

També pots passar variables GraphQL:

```graphql
query TirarDau($tirades: Int!, $cares: Int) {
  tirarDau(numVegades: $tirades, numCares: $cares)
}
```

El fitxer `m04-PassemArgumentsClient.html` proporciona controls de navegador i `m04-PassemArgumentsClient.js` envia la consulta amb `fetch`.
