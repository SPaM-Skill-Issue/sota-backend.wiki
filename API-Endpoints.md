# Common Routes

**Update: The IDs for everything will be in `Integer` or `Number`**

## GET /sports

Returns sports name associating with each ID.

```js
{
	1: "Atheletics",
	2: "Archery",
	3: "Artistic Gymnastics",
	4: "Artistic Swimming",
	...
	45: "Wrestling"
}
```

## GET /sport/:id

Returns sport details corresponding with `id`.

```js
{
	sport_id: 1,
	sport_name: "Atheletics",
	sport_summary: "The track programme includes sprints, middle-distance and long-distance events...\ Two kinds of event...",
	sport_types: [
		{
			type_id: 1,
			type_name: "Men 100m",
			participating_countries: [
				"US", "DE", "JP"
			]
		},
		{
			type_id: 2,
			type_name: "Women 100m",
			participating_countries: [
				"FR", "GR"
			]
		}
	],
	participating_countries: [
		"US", "DE", "JP", "FR", "GR", ...
	]
}
```

## GET /sport/all

Returns all sport details available in the system as JSON list.

```js
[
	{
		sport_id: 1,
		sport_name: "Atheletics",
		sport_summary: "The track programme includes sprints, middle-distance and long-distance events...\ Two kinds of event...",
		sport_types: [
			{
				type_id: 1,
				type_name: "Men 100m",
				participating_countries: [
					"US", "DE", "JP", "FR"
				]
			},
			{
				type_id: 2,
				type_name: "Women 100m",
				participating_countries: [
					"FR", "GR"
				]
			}
		],
		participating_countries: [
			"US", "DE", "JP", "FR", "GR", ...
		]
	},
	...
]
```

## GET /medals

Returns an overall of all countries, showing the count of medals each one has. The country codes are keys.

```js
{
	"FR": {
		gold: 100,
		silver: 100,
		bronze: 100
	},
	"US": {
		gold: 100,
		silver: 100,
		bronze: 100
	}
}
```

## GET /medal/c/:country_code

Returns an overall medal of a country with code `country_code` along with sports achieved.

```js
{
	country: :country_code,
	country_name: "France",
	gold: 100,
	silver: 100,
	bronze: 100,
	individual_sports: [
		{
			sport_id: 1,
                        sport_name: "Atheletics",
			gold: 10,
			silver: 10,
			bronze: 10,
                        sub_sports: [
                        	{
					sub_id: 1,
					sub_name: "100m Men",
					gold: 1,
					silver: 1,
					bronze: 0
				},
				...
                        ]
		}
	]
}
```

## GET /medal/s/:sport_id

Returns an overall medal of a sport with id `sport_id` along with countries.

```js
{
	sport: :sport_id,
	sport_name: "Atheletics",
	gold: 100,
	silver: 100,
	bronze: 100,
	individual_countries: [
		{
			country_code: "FR",
                        country_name: "France",
			gold: 10,
			silver: 10,
			bronze: 10,
			sub_sports: [
                        	{
					sub_id: 1,
					sub_name: "100m Men",
					gold: 1,
					silver: 1,
					bronze: 0
				},
				...
                        ]
		}
	]
}
```

## GET /medal/s/:sport_id/t/:type_id

Returns an overall medal of a sport type with id `type_id` along with countries.

```js
{
	sport: :sport_id,
	sport_name: "Atheletics",
	sub_sport_id: :type_id,
	sub_sport_name: "100m Men",
	gold: 1,
	silver: 2,
	bronze: 1,
	individual_countries: [
		{
			country_code: "FR",
                        country_name: "France",
			gold: 1,
			silver: 0,
			bronze: 1
		},
		...
	]
}
```

## GET /audient

Returns a list of audient information.

```js
[
	{
        	country: "FR",
        	sport_ids: [ 1, 2, 3 ],
        	gender: "M",
        	age: 30
        },
        {
         	country: "TH",
        	sport_ids: [ 11, 12 ],
        	gender: "F",
        	age: 24
        },
        ...
]
```

# POC --> IOC Routes

## POST /medals/update_medal

Updates (modify/set) the medal count on each sport for each countries. Requires `Authorization` header with a bearer token. (Token route is kept as internal secrecy.)

Requires an `application/json` body, with the following values:

|Key|Type|Required?|Description|
|:--|:--|:-:|:--|
|`sport_id`|`number`|✅|ID of the sport associated with medals payload|
|`sport_type_id`|`number`|✅|ID of the type of sport associated with medals payload|
|`participants`|`list` of [Participant Medals Partial](#participant-medals-partial)|✅|List containing partials of participants' medals|
|`timestamp`|`datetime`|❌|ISO-8601 compliant datetime formatted string or UNIX timestamp. This is not required, if provided, the data will store with the provided timestamp.|

### Participant Medals Partial
|Key|Type|Required?|Description|
|:--|:--|:-:|:--|
|`country`|`string`|✅|ISO-3166 Alpha-2 code of country|
|`medal`|`Object`|✅|Object containing medal for `gold`, `silver` and `bronze` each paired with an integer.|

Example:

```js
{
	sport_id: 1,
	sport_type_id: 1,
	participants: [
		{
			country: "FR",
			medal: {
				gold: 1,
				silver: 0,
				bronze: 1
			}
		},
		...
	]
}
```

> **Note:** If this payload is sent 2 or more times, our database will have 1 Gold medals, 0 Silver medals and 1 Bronze medals for France, Sport ID = 1 and Sport Type ID = 1.

# Audience --> IOC Routes

## POST /audient/update_audient_info

Adds audience info to track statistics of those who are following the Olympics. Requires `Authorization` header with a bearer token. (Token route is kept as internal secrecy.)

Requires an `application/json` body with a single key `audience`, with the following values:

|Key|Type|Requires?|Description|
|:--|:--|:-:|:--|
|`id`|`string`|✅|ID of audience (use for updating)|
|`country_code`|`string`|✅|ISO-3166 Alpha-2 code of country|
|`sport_id`|`list` of `number`|✅|ID(s) of sport associated with an audient|
|`gender`|`string Enum` of [`M`, `F`, `N`]|✅|Gender of audient|
|`age`|`number`|✅|Age of audient|

Example:

```js
{
    audience: [
        {
	    id: "12389481923",
            country_code: "FR",
            sport_id: [ 1, 2, 3 ],
            gender: "M",
            age: 30
        },
        {
	    id: "45934397285",
            country_code: "TH",
            sport_id: [ 11, 12 ],
            gender: "F",
            age: 24
        },
        ...
    ]
}
```

# Things to Note
* Naming convention for each keys in the JSON body are in `snake_case`. This ensures our workflow with FastAPI.
* All country codes are ISO-3166 compliant. There are plenty of libraries that parses these codes, so we don't need to always send the names of countries.