# Get a card by it's ID

**URL** : `/api/card/{id}`

**Method** : `GET`

**Data constraints**

```json
{
    "links": "[none|name|extended]",
    "categories": "[boolean]"
}
```
- if `name`option is given, you'll get the id and name of the links
- if `extended` option is given, you'll get id, name, level1 infos and level10 infos of the links
- default value of `links` is `none`
- default value of `categories` is `false`

**Data example**

```json
{
    "links": "name",
    "categories": true
}
```

## Success Response

**Code** : `200 OK`

**Content example**
`GET /api/card/55`

```json
{
        "id": 55,
        "name": "Son Gohan Super Saiyan 2 (enfant)",
        "title": "Choc à pleine puissance",
        "image": "https://dokkanessentials.com/img/thumb/card55.png",
        "type": "TEC",
        "classe": "super",
        "links": [
            {
                "id": 4,
                "name": "Race saiyan (+700 att)"
            },
            {
                "id": 5,
                "name": "Briser la limite (+2 ki)"
            },
            {
                "id": 6,
                "name": "Paré au combat (+2 ki)"
            },
            {
                "id": 8,
                "name": "Super Saiyan (+10% att)"
            },
            {
                "id": 9,
                "name": "Kamehameha (+2500 att)"
            },
            {
                "id": 20,
                "name": "Guerrier doré (+1 ki, -2000 def adv.)"
            },
            {
                "id": 136,
                "name": "Âme vs âme (+1 ki)"
            }
        ],
        "categories": [
            {
                "id": 3,
                "name": "Cyborg - Saga de cell"
            },
            {
                "id": 10,
                "name": "Kamehameha"
            },
            {
                "id": 16,
                "name": "Famille de Son Goku"
            },
            {
                "id": 18,
                "name": "Saiyan de sang-mêlé"
            },
            {
                "id": 24,
                "name": "Puissance maximale"
            },
            {
                "id": 38,
                "name": "Enfant"
            }
        ]
    }
```

## Error Response

**Condition** : If the ID given does not exist.

**Code** : `404 NOT FOUND`

**Content** :

```json
{
    "error": "No card found"
}
```