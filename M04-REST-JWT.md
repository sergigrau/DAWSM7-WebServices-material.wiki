# M04 - JWT

`M04_REST_JWT.js` mostra un flux bàsic de creació i verificació de JSON Web Tokens amb Express i `jsonwebtoken`.

## Execució

```bash
npm install
node M04_REST_JWT.js
```

El servidor escolta al port 8888.

## Rutes

| Mètode | Ruta | Operació |
| --- | --- | --- |
| GET | `/hora` | Retorna l'hora actual |
| POST | `/login` | Valida les credencials de demostració i emet un token |
| POST | `/verifica` | Verifica el token rebut |

Credencials de demostració incloses al codi: `Sergi` / `1234` i `Joan` / `5678`.

```bash
curl -X POST http://localhost:8888/login \
  -H "Content-Type: application/json" \
  -d '{"nom":"Sergi","password":"1234"}'

curl -X POST http://localhost:8888/verifica \
  -H "Content-Type: application/json" \
  -d '{"access_token":"TOKEN_REBUT_DEL_LOGIN"}'
```

El token de demostració caduca al cap de tres hores. Aquest exemple manté les contrasenyes i la clau de signatura al codi; és material didàctic, no una configuració adequada per a producció.
