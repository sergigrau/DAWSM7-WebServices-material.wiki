# M01 - REST bàsica

Aquest exemple introdueix un servidor Express amb rutes GET i una col·lecció d'alumnes en memòria. El codi és a `M01_REST_basic.js`.

## Execució

Des de l'arrel del repositori:

```bash
npm install
node M01_REST_basic.js
```

El servidor escolta al port 3000.

## Rutes

| Mètode | Ruta | Resultat |
| --- | --- | --- |
| GET | `/` | Salutació |
| GET | `/api/alumnes` | Llista d'alumnes |
| GET | `/api/alumnes/:codi` | Alumne identificat pel codi |

Exemple:

```bash
curl http://localhost:3000/api/alumnes
curl http://localhost:3000/api/alumnes/1
```

Si el codi no existeix, el servidor retorna l'estat HTTP 404. Les dades inicials són definides al mateix fitxer i no es desen en una base de dades.
