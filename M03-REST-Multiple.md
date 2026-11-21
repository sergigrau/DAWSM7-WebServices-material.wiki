# M03 - REST múltiple

`M03_REST_multiple.js` gestiona una col·lecció de productes. Cada producte té una categoria (`cat`), un nom i un preu.

## Execució

```bash
npm install
node M03_REST_multiple.js
```

El servidor escolta al port 3000.

## Rutes

| Mètode | Ruta | Operació |
| --- | --- | --- |
| GET | `/api/productes` | Llistar tots els productes |
| GET | `/api/productes/:cat` | Llistar productes d'una categoria |
| GET | `/api/productes/:cat/:nom` | Consultar un producte |
| POST | `/api/productes` | Afegir un producte |
| PUT | `/api/productes/:cat/:nom` | Substituir un producte |
| DELETE | `/api/productes/:cat` | Esborrar productes d'una categoria |
| DELETE | `/api/productes/:cat/:nom` | Esborrar un producte |

Exemples:

```bash
curl http://localhost:3000/api/productes
curl http://localhost:3000/api/productes/ORD
curl http://localhost:3000/api/productes/ORD/ASUS

curl -X POST http://localhost:3000/api/productes \
  -H "Content-Type: application/json" \
  -d '{"cat":"ORD","nom":"DELL","preu":950}'
```

Les dades s'emmagatzemen en un array en memòria. Una categoria o un producte inexistent en les consultes GET retorna 404.
