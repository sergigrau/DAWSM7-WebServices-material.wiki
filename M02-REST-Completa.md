# M02 - REST completa

`M02_REST_complet.js` amplia l'exemple anterior amb operacions CRUD sobre alumnes. Les dades es conserven només mentre el procés del servidor està actiu.

## Execució

```bash
npm install
node M02_REST_complet.js
```

El servidor escolta al port 3000. Envia les dades com a JSON (`Content-Type: application/json`) o com a formulari codificat.

## Rutes

| Mètode | Ruta | Operació |
| --- | --- | --- |
| GET | `/api/alumnes` | Llistar alumnes |
| GET | `/api/alumnes/:codi` | Consultar un alumne |
| POST | `/api/alumnes` | Afegir un alumne |
| PUT | `/api/alumnes/:codi` | Modificar un alumne |
| DELETE | `/api/alumnes/:codi` | Esborrar un alumne |

Exemples:

```bash
curl http://localhost:3000/api/alumnes

curl -X POST http://localhost:3000/api/alumnes \
  -H "Content-Type: application/json" \
  -d '{"codi":4,"nom":"PERE"}'

curl -X PUT http://localhost:3000/api/alumnes/4 \
  -H "Content-Type: application/json" \
  -d '{"codi":4,"nom":"MARIA"}'

curl -X DELETE http://localhost:3000/api/alumnes/4
```

El middleware `express.json()` analitza els cossos JSON, i `express.urlencoded()` permet rebre formularis.
