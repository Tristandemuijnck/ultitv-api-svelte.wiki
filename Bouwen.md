# Rebuild
Nu ik de basis van de API heb gemaakt in Express en mijn eigen repository is het tijd om de API te rebuilden met Svelte. Dit zorgt ervoor dat mijn versie van de API makkelijk kan worden geimplementeerd in de [UltiTV API Repository](https://github.com/fdnd-agency/ultitv/tree/api).

## Start en onderzoek
Ik ben begonnen met het clonen van de repository. Vervolgens heb ik gekeken naar de files van de al bestaande versie van de API, waar ik er al gauw achter kwam dat beide projecten veel op elkaar lijken wat betreft code opzet. Ik ga mijn queries schrijven in de V2 map van de API om er voor te zorgen dat de huidige API blijft werken. Het testen zal dan ook lokaal gebeuren totdat de API klaar is voor gebruik.

![image](https://user-images.githubusercontent.com/43402897/235310096-07b8bff8-7340-4977-becd-14fa6dee26bb.png)

## Basic Queries
Als eerst ben ik aan de slag gegaan met het [maken van eenvoudige queries](https://github.com/fdnd-agency/ultitv/commit/76fa0bd3ad50ce8363566c9cc0dfae030bf5d111). Dit houdt in dat ik alle informatie kan ophalen per hygraph model.

![image](https://user-images.githubusercontent.com/43402897/235310182-84874bc7-32e1-4f06-ae1e-1358b63edcd2.png)

Het was niet nodig om deze queries aan te passen, omdat ik bij zowel Express als Svelte gebruik maak van GraphQL queries en de bijbehorende package "graphql-request".

Hieronder volgt een voorbeeld van de file layout in **Express**.

```javascript
export async function getPlayers(req) {

    const name = req.query.name || ""

    // GraphQL Query
    const query = gql`
        {
            players(where: {name_contains: "${name}"}) {
                id
                name
                jerseyNumber
                gender
                team {
                    name
                }
                height
                pronounced
                pronouns
                facts {
                    question{
                        title
                    }
                    answer
                }
            }
        }
    `

    // GraphQL Request
    const data = await client.request(query)
    return data
}
```

Vervolgens is dit een voorbeeld van dezelfde code in **Svelte**. Het verschil hierbij is het opsplitsen van functies voor het requesten van data.

```javascript
export async function GET() {
    const query = queryGetPlayers()
    const data = await hygraphOnSteroids.request(query)
    return new Response(JSON.stringify(data), responseInit)
}

function queryGetPlayers(){
    return gql`
    query getPlayers{
        players {
            id
            name
            jerseyNumber
            gender
            team {
                name
            }
            height
            pronounced
            pronouns
            facts {
                question{
                    title
                }
                answer
            }
        }
    }
`
}
```

## Filtering queries
Nu ik de basic queries heb overgezet kan ik beginnen aan het maken van [queries op basis van user input](https://github.com/fdnd-agency/ultitv/commit/a3cca30dfa3f67564c71afc33ccf2f4e0c112b0d).

### First
Ten eerste voeg ik een optie toe om het eerste aantal resultaten op te halen van de gewenste model. Bijvoorbeeld de eerste speler uit het spelers object. Dit doe ik door in de url te zoeken naar de "first" parameter. Als de first parameter niet wordt meegegeven met de url default de waarde van first naar 5. 
```javascript
const first = Number(url.searchParams.get('first') ?? 5)
```

### Skip
Ten tweede komt er de optie bij om een aantal resultaten over te slaan. Bijvoorbeeld de eerste twee spelers uit het spelers object. Dit zorgt ervoor dat de derde speler dan wordt weergegeven. Dit is mogelijk met de "skip" parameter. Als de parameter niet wordt meegegeven default deze naar 0.
```javascript
const skip = Number(url.searchParams.get('skip') ?? 0)
```

### ID
Ten slotte komt er de optie bij om op basis van ID resultaten weer te geven. Bijvoorbeeld een speler met een specifieke ID. Dit zorgt ervoor dat enkel de speler met de meegestuurde ID wordt weergegeven. Dit is mogelijk door het gebruik van `where: { id: $id })` in de GraphQL query.
```javascript
players(first: $first, skip: $skip, where: { id: $id }){
```

Vervolgens worden de variabelen meegestuurd met de request, waarna deze in de query wordt gebruikt. 
```javascript
// export async function GET()
const data = await hygraphOnSteroids.request(query, { first, skip, id })

// function queryGetPlayers
return gql`
    query getPlayers($first: Int, $skip: Int, $id: ID){
        players(first: $first, skip: $skip, where: { id: $id }){
...
}
```

## Docs
Nu ik tevreden ben met de response kant van de API ga ik aan de slag met het schrijven van documentatie voor de API. Ik doe dit op dezelfde manier als de documentatie voor de v1 versie van de API. 

### Layout reset
Ik maak de documentatie binnen de v2 route in docs (/docs/v2). Als ik nu mijn eigen navigatie linkjes wil plaatsen krijg ik een dubbel navigatie component. Dit kan ik oplossen door de layout van routes folder te gebruiken. Het overwriten van een layout kan met de volgende file name `+layout@.svelte`. Hier is `@` de naam van de route layout die je wilt gebruiken (In dit geval dus de layout van de route folder oftewel de root).

Vervolgens kan ik de data van het Documentation component aanpassen naar de gewenste links.
```javascript
<script>
	import { Documentation} from '@fdnd/components';

	const data = {
		Players: {
			GET: '/docs/v2/players#get'
		},
		Teams: {
			GET: '/docs/v2/teams#get'
		},
		Questions: {
			GET: '/docs/v2/questions#get'
		},
		Games: {
			GET: '/docs/v2/games#get'
		},
		Stats: {
			GET: '/docs/v2/stats#get'
		}
	};
</script>

<Documentation {data}>
	<slot />
</Documentation>
```   

## POST
Het is belangrijk dat er de mogelijkheid is binnen de API om POST requests te doen. Ik heb ervoor gekozen om voor 4 endpoints een POST te maken.

* Players
    * POST voor het toevoegen van nieuwe spelers, gekoppeld aan een team.
* Teams
    * POST voor het toevoegen van nieuwe teams.
* Questions
    * POST voor het toevoegen van nieuwe questions.
* Facts
    * POST voor het toevoegen van nieuwe facts, gekoppeld aan een question en speler.

Om te beginnen met de POST queries heb ik de data uit de request nodig. Dit doe ik door de request parameter mee te geven aan de POST function. Vervolgens zet ik deze data in de variabele requestData. 

```javascript
export async function POST({ request }) {
    const requestData = await request.json()
```

### Team
Daarna ga ik aan de slag met de mutation queries. Deze variëren in moelijkheid. Een voorbeeld van een simpele mutation query, is de query voor het toevoegen van een team.

```javascript
const mutation = gql`
        mutation createTeam($name: String!, $country: String!, $seeding: Int!, $iso2: String, $iso3: String, $olympicCode: String){
            createTeam(
                data: {
                    name: $name
                    country: $country
                    seeding: $seeding
                    iso2: $iso2
                    iso3: $iso3
                    olympicCode: $olympicCode
                }
            ){
                id
            }
        }
    `
``` 

Ik begin met het toewijzen van types aan de verschillende variables. Vervolgens zet ik de variables bij de juiste fields in het data object. Als response krijg ik de id van het nieuwe team terug.

### Players
De moeilijkheidsgraad gaat omhoog als het om de players POST gaat. Hier moet een speler gekoppeld worden aan een bestaand team. Dit heb ik gedaan met `connect`. Dit zorgt ervoor dat ik een player kan koppelen aan een team gebaseerd op de team id. Als er een nieuwe team gemaakt moet worden kan dit met `create` in plaats van `connect`.

```javascript
const mutation = gql`
        mutation createPlayer($name: String!, $jerseyNumber: Int!, $gender: Gender, $height: Int, $pronounced: String, $pronouns: String, $team: ID!){
            createPlayer(
                data: {
                    name: $name
                    jerseyNumber: $jerseyNumber
                    height: $height
                    pronounced: $pronounced
                    pronouns: $pronouns
                    gender: $gender
                    team: {
                        connect: {
                            id: $team
                        }
                    }
                }
            ){
                id
            }
        }
    `
```

### Facts
De moeilijkste mutation was het toevoegen van facts aan een player. Hier moest een verbinding komen met questions en er moest een verbinding komen met een reference. De verbinding met questions is op dezelfde manier gedaan als teams hierboven, maar de verbinding met een reference was iets lastiger. Voor de reference zijn 2 types mogelijk, Player & Team. Dit zorgt ervoor dat er facts kunnen worden toegevoegd op zowel een player als een team. Ik heb er voor nu voor gekozen om alleen player facts toe te kunnen voegen. Uitbreiding naar player EN team is voor een verdere fase binnen dit project. 

```javascript
const mutation = gql`
        mutation createFact($answer: String!, $question: ID!, $reference: ID){
            createFact(
                data: {
                    answer: $answer,
                    question: {
                        connect: {
                            id: $question
                        }
                    },
                    reference: {
                        connect: {
                            Player: {
                                id: $reference
                            }
                        }
                    }
                }
            ){
                id
            }
        }
    `
``` 

## Publication
Om de nieuw aangemaakt POSTS beschikbaar te maken als GET data moeten de nieuwe POSTS een PUBLISHED status krijgen binnen Hygraph. Hier is ook een mutation voor in de vorm van `publish<naam van model>`. Ook is het mogelijk om alle andere models waar de nieuwe POST mee is verbonden te publishen. Dit kan met de `publishMany<naam van model>Connection` mutation.

### Simpele publication mutation
Een voorbeeld van een simpele publication mutation is de publication voor nieuwe teams.

```javascript
const publication = gql`
        mutation publishTeam($id: ID!){
            publishTeam(where: { id: $id }, to: PUBLISHED){
                id
            }
        }
    `
```

### Double layered publication mutation
Een voorbeeld van een double layered publication mutation is de publication van players. Hier moet zowel de player zelf, als het team waar de speler aan is gekoppeld gepubliceerd worden. 

```javascript
const publication = gql`
        mutation publishPlayer($id: ID!){
            publishPlayer(where: { id: $id }, to: PUBLISHED){
                id
            }
            publishManyTeamsConnection(to: PUBLISHED){
                edges{
                    node{
                        id
                    }
                }
            }
        }
    `
```

## POST execution
Het uitvoeren van een POST request gaat als volgt. Als eerst wordt er gechecked of alle data in requestData de juiste types heeft. 

```javascript
// Check request data
if (!requestData.name || typeof requestData.name !== 'string') {
    errors.push({ field: 'name', message: 'name should exist and have a string value' })
}

if (!requestData.jerseyNumber || typeof requestData.jerseyNumber !== 'number') {
    errors.push({ field: 'jerseyNumber', message: 'jerseyNumber should exist and have a number value' })
}
```

Als hier een error aanwezig is wordt deze in de errors array gezet en wordt de function gereturned met status code 400. 

```javascript
if (errors.length > 0){
        return new Response(
            JSON.stringify({
                errors: errors,
            }),
            { status: 400 }
        )
    }
```

Ten tweede wordt de mutation uitgevoerd met een request naar de endpoint binnen Hygraph met write rechten. Hier wordt de mutation query samen met de requestData meegestuurd. 

```javascript
const data = await hygraph
        .request(mutation, {...requestData})
...
```
Vervolgens wordt de publication mutation uitgevoerd. Hier wordt de publication mutation query samen met de id van de net aangemaakte (in dit geval) speler meegestuurd en worden enige errors opgevangen en in de errors array gezet.

```javascript
...
.then((data) => {
            return (
                // Execute publication
                hygraph.request(publication, { id: data.createPlayer.id ?? null })
                // Catch error if publication fails
                .catch((error) => {
                    errors.push({ field: 'HyGraph', message: error})
                })
            )
        })
        // Catch error if mutation fails
        .catch((error) => {
            errors.push({ field: 'HyGraph', message: error})
        })
```

Ten slotte wordt er een Response teruggestuurd als alles goed is verlopen. 

```javascript
return new Response(
        JSON.stringify({
            data: data && data.publishPlayer,
        }),
        responseInit
    )
```
