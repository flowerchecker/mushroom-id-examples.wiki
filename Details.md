There is a list of additional information about mushrooms you can get in response of the [`/identification`](https://github.com/flowerchecker/Mushroom-id-API/wiki/Request-identification) or [`/identification/<access_token>`](https://github.com/flowerchecker/Mushroom-id-API/wiki/Retrieve-identification) request.
To get specific information, include strings listed below in the list of `details` parameter.

If you want to get, for example, *common names*, *rank* and *URL* of the suggested mushroom, this should be in your request included in GET parameters: `...?details=common_names,rank,url`.

The default language is English, if you want details in different languages include the `language` parameter in the optional GET parameters in your request. Available details in the different languages are the following: _common names_, _url_, and _url_ for look alike species. 

**Mushroom ID API provides the following details:**
* [Common names](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#common-names)
* [Taxonomy](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#taxonomy)
* [URL](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#url) 
* [Rank](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#rank)
* [Edibility](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#edibility)
* [Psychoactivity](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#psychoactivity)
* [Characteristics](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#characteristics)
* [Look-alikes](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#look-alikes)
* [GBIF species ID](https://github.com/flowerchecker/Mushroom-id-API/wiki/Details/#gbif-species-id) 

## Common names
`...?details=common_names`

The response contains a list of strings with common names of the mushroom.

Output example:
```JSON
"common_names": {
    "en": [
        "Fly agaric"
    ]
    "de": [
        "Fliegenpilz"
    ]
},
```

## Taxonomy
`...?details=taxonomy`

The response contains a list of strings with the scientific taxonomy.

Output example:
```JSON
"taxonomy": {
      "kingdom": "Fungi",
      "phylum": "Basidiomycota",
      "family": "Amanitaceae",
      "order": "Agaricales",
      "genus": "Amanita"
}
```
## URL
`...?details=url`

The response contains a string with the link to the page with the insect profile (usually Wikipedia).

Output example:
```JSON
"url": {
    "en": "https://en.wikipedia.org/wiki/Amanita_muscaria",
    "de": "https://de.wikipedia.org/wiki/Fliegenpilz",
    "global": "https://www.gbif.org/species/8168319"
},
```
## Rank
`...?details=rank`

The response contains a string with the taxonomic rank of the suggested class.

Output example:
```JSON
"rank": "species"
```
## Edibility
*⚠️ We do not guarantee data correctness and are not responsible for any damage or injury caused by the interpretation of the provided information.*

`...?details=edibility`

The response contains a string with a piece of information on the edibility of suggested mushroom species. 

Output example:
```JSON
"edibility": "poisonous"
```

Possible values and their description:
* `choice`: mushrooms that are highly regarded for their edibility and broadly used in kitchen
* `edible`: mushrooms that are safe to eat
* `edible when cooked`: mushrooms that are only edible when cooked
* `caution`: there is an advice of caution related to the edibility of a mushroom, such as reports of an irritated stomach, or their easz confusion with poisonous mushroom species.
* `medicinal`: mushrooms that are valued for their medicinal properties
* `inedible`: mushrooms that are not considered edible
* `poisonous`: mushrooms that are toxic and should not be eaten
* `deadly`: mushrooms that can cause a deadly poisoning

## Psychoactivity
*⚠️ We do not guarantee data correctness and are not responsible for any damage or injury caused by the interpretation of the provided information.*

`...?details=psychoactive`

The response contains a string with a piece of information on the psychoactivity of suggested mushroom species in boolean.

Output example:
```JSON
"psychoactive": "true"
```
## Characteristics
`...?details=characteristic`

The response contains a list of strings with the characteristics of the suggested mushroom species.

Output example:
```JSON
"characteristic": {
      "hymenium type": "lamella",
      "spore print color": "white",
      "mushroom cap shape": "flat mushroom cap or convex mushroom cap",
}
```

Possible values are the following: `hymenium attachment`, `hymenium type`, `mushroom cap shape`, `mushroom ecological type`, `spore print color`, `stipe character`.

## Look-alikes
`...?details=look_alike`

The response contains a JSON structure with a list of mushrooms that are frequently confused with the suggested species including localized url and entitidy_id.


Output example:
```JSON
"look_alike": [
    {
        "url": {
            "en": "https://en.wikipedia.org/wiki/Amanita_parcivolvata",
            "de": "https://en.wikipedia.org/wiki/Amanita_parcivolvata",
            "global": "https://www.gbif.org/species/8338709"
        },
        "entity_id": "gbif:8338709",
        "name": "Amanita parcivolvata"
    },
    {
        "url": {
            "en": "https://en.wikipedia.org/wiki/Amanita_caesarea",
            "de": "https://de.wikipedia.org/wiki/Kaiserling",
            "global": "https://www.gbif.org/species/5240269"
        },
        "entity_id": "gbif:5240269",
        "name": "Amanita caesarea"
    },
],
```

## GBIF species ID
`...?details=gbif_id`

The response contains a string with the id number from [GBIF](https://www.gbif.org/). 

Output example:
```JSON
"gbif_id": "8168319"
```

