# DAWSM7 - Web Services

Benvingut/da a la wiki del projecte **DAWSM7-WebServices-material**. Aquesta documentació presenta els exemples REST i GraphQL del repositori i indica com executar-los.

## Requisits i execució

- Node.js 26
- Express 5
- Instal·la les dependències del projecte des de l'arrel amb `npm install`.
- Executa cada servidor des de l'arrel amb `node nom-del-fitxer.js`.
- Els exemples són educatius i mantenen les dades en memòria; en reiniciar el servidor, es perden.
- Executa un servidor cada vegada: els exemples REST comparteixen el port 3000 i els exemples GraphQL comparteixen el port 4000. L'exemple JWT escolta al port 8888.
- Els endpoints GraphQL utilitzen `graphql-http`; no inclouen una interfície GraphiQL. Fes servir curl, Postman o un client GraphQL.
- `m09_modular` és un paquet independent: instal·la'n les dependències dins d'aquesta carpeta abans d'executar-lo.

## REST

| Mòdul | Contingut | Exemple |
| --- | --- | --- |
| [M01 - REST bàsica](M01-REST-Basica) | Express, rutes i consulta de dades | `M01_REST_basic.js` |
| [M02 - REST completa](M02-REST-Completa) | Operacions CRUD amb alumnes | `M02_REST_complet.js` |
| [M03 - REST múltiple](M03-REST-Multiple) | Rutes de productes amb categoria i nom | `M03_REST_multiple.js` |
| [M04 - JWT](M04-REST-JWT) | Token d'accés i verificació | `M04_REST_JWT.js` |

## GraphQL

| Mòdul | Contingut | Exemple |
| --- | --- | --- |
| [M01 - Introducció](M01-GraphQL-Introduccio) | Primera consulta i client amb `fetch` | `m01-ConsultaBasica.js`, `m02-ConsultaBasicaServidor.js` |
| [M03 - Tipus bàsics](M03-GraphQL-Tipus-Basics) | `String`, `Float`, `Int` i llistes | `m03-TipusBasics.js` |
| [M04 - Arguments](M04-GraphQL-Arguments) | Arguments obligatoris i opcionals | `m04-PassemArguments.js` |
| [M05 - Tipus complexos](M05-GraphQL-Tipus-Complexos) | Tipus d'objecte i camps calculats | `m05-Tipus.js` |
| [M06 - Mutacions](M06-GraphQL-Mutacions) | Mutacions, entrada i dades en memòria | `m06-Mutacions.js`, `m06-Mutacions2.js` |
| [M07 - Context de petició](M07-GraphQL-Context-Peticio) | Lectura de la IP de la petició | `m07-Autenticacio.js` |
| [M08 - Tipus avançats](M08-GraphQL-Tipus-Avancats) | Esquema amb l'API de tipus de GraphQL | `m08-TipusAvançats.js` |
| [M09 - GraphQL complet](M09-GraphQL-Complet) | CRUD d'alumnes i estructura modular | `m09-GraphQL_Complet.js`, `m09_modular/` |

## Tecnologies

- Node.js 26
- Express 5
- GraphQL
- `graphql-http`
- JavaScript
