# M09 - GraphQL modular

La carpeta `m09_modular/` separa l'aplicació en mòduls:

| Fitxer | Responsabilitat |
| --- | --- |
| `app.js` | Crea Express, carrega l'esquema i inicia el servidor |
| `schema.graphql` | Declara els tipus, les consultes i les mutacions |
| `resolvers.js` | Implementa les operacions GraphQL |
| `db.js` | Proporciona la col·lecció d'alumnes en memòria |

## Instal·lació i execució

Aquest exemple té el seu propi `package.json`. Des de l'arrel del repositori:

```bash
cd m09_modular
npm install
npm start
```

El servidor escolta al port 4000. L'endpoint és `http://localhost:4000/graphql`; la ruta arrel mostra una pàgina amb exemples.

## Consulta d'exemple

```graphql
{
  obtenirAlumnes {
    codi
    nom
  }
}
```

Les mutacions permeten afegir, modificar i esborrar alumnes. L'esquema i els resolvers estan separats perquè sigui més fàcil ampliar cada part sense concentrar tota l'aplicació en un sol fitxer.
