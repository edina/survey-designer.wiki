This is the Survey Format that is compliant with COBWEB and Crowd Survey project. It is a JSON based format. 

### Survey

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| title | string | true | The title of the form |
| [geoms](#geoms) | array | true |  |
| [recordLayout](#record-layout) | object | false | |
| [layout](#layout) | object | false | |
| [fields](#fields) | object | true | |

Example: 
```
{
    "title": "My title",
    "geoms": <geoms>,
    "recordLayout": <recordLayout>,
    "layout": <layout>,
    "fields": <fields>
}
```

### Geoms

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| geoms | array | true | The values are point, line, polygon, bbox |

Example
```
{
    "geoms": [
        "point",
        "bbox"
    ]
}
```

### Record-layout
It is responsible for choosing which fields to be included on the records list in the mobile app e.g. text only or text and image or text description and image etc.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| headers | array | true | It can be empty or have the ids of the fields |

Example
```
 "recordLayout": {
     "headers": ["text-1", "image-1"]
 }
```

### Layout

It is responsible for configuring which fields are on which sections. The plan is each section to be on different page.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| elements | array | true | It can be empty or having objects|

```
"layout": {
    "elements": [<section>, <section>]
}

```

### Section


| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| type | string | true | values: section |
| id | string | true | |
| title | string | true | |
| fields | array | true | including the fields that belong to this section|

Example: 

```
{
    "type": "section",
    "id": "section-1",
    "title": "A. Start surveying",
    "fields": [
        "text-1",
        "radio-1",
        "radio-2",
        "radio-3",
        "radio-4",
        "radio-5"
    ]
}
```

### Fields

It is responsible for configuring all the fields that are part of this survey.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| [fields](#field) | array | true | an array of fields |

Example:
```
"fields": [<field>, <field>]
```

### Field

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| id | string | true | |
| type | string | true | values: text, textarea, radio, checkbox, select, image, dtree, audio, warning |
| label | string | true | question of the survey |
| required | boolean | true | required or not field |
| persistent | boolean | true | use previous values as default ones |
| [properties](#property) | object | true | |

Example:
```
{
    "id": "text-1",
    "type": "text",
    "label": "1. Date of survey",
    "required": true,
    "persistent": true,
    "properties": {
    }
}
```

### Property

Each field needs some extra properties that are different depending on the field type.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| other | boolean | true | Used by radio, checkbox. For having extra option other that is editable |
| options | array | true | It applies for checkbox, radio, select and it's the options for them  |
| filename | string | true | It's used by decion-tree field |
| step | integer | true | It's used by range |
| min | integer | true | It's used by range |
| max | integer | true | It's used by range |
| prefix | string | false | It's used by text and is the default base name for records |
| placeholder | string | false | Used by text and textarea |
| max-chars | integer | false | Used by text, limitation of chars on the field |
| visibility | object | false | Make this field visible when a previous answer has been selected. |
| blur-threshold | integer | false |  |
| los | boolean | false |  |
| multi-image | boolean | false |  |

Examples:

Text:
```
"properties": {
    "prefix": "record",
    "placeholder": "Place default text here (if any)",
    "max-chars": "30"
}
```

Textarea:
```
"properties": {
    "placeholder": "(management actions, policy changes etc). Description and importance."
}
```

Range: 
```
"properties": {
    "step": "0.1",
    "min": "0",
    "max": "10"
}
```


Radio:
```
"properties": {
	"other": true,
	"visibility": {
		"id": "radio-2",
		"rule": "equal",
		"answers": ["No"]
	},
	"options": [{
		"value": "Street",
		"image": {
			"src": "5a.jpg"
		}
	}, {
		"value": "Garden",
		"image": {
			"src": "5b.jpg"
		}
	}, {
		"value": "School",
		"image": {
			"src": "5c.jpg"
		}
	}, {
		"value": "Park",
		"image": {
			"src": "5d.jpg"
		}
	}, {
		"value": "Open Field",
		"image": {
			"src": "5e.jpg"
		}
	}, {
		"value": "Hedge",
		"image": {
			"src": "5f.jpg"
		}
	}, {
		"value": "Woodland edge",
		"image": {
			"src": "5g.jpg"
		}
	}, {
		"value": "Inside Woodland",
		"image": {
			"src": "5h.jpg"
		}
	}]
}
```

Checkbox:
```
"properties": {
	"other": false,
	"options": [{
		"value": "Brown leaf edges",
		"image": {
			"src": "15a.png"
		}
	}, {
		"value": "Brown spots",
		"image": {
			"src": "15b.png"
		}
	}, {
		"value": "Leaves all brown",
		"image": {
			"src": "15c.png"
		}
	}, {
		"value": "None",
		"image": {
			"src": "15d.png"
		}
	}]
}
```

Select:
```
"properties": {
	"options": [{
		"value": "Alder"
	}, {
		"value": "Ash"
	}, {
		"value": "Beech"
	}, {
		"value": "Birch"
	}, {
		"value": "Cherry"
	}, {
		"value": "Hazel"
	}, {
		"value": "Hornbeam"
	}, {
		"value": "Horse chestnut"
	}, {
		"value": "Lime"
	}, {
		"value": "London Plane"
	}, {
		"value": "Other"
	}]
}
```

Image
```
"properties": {
    "los": false,
    "multi-image": true,

}
```


Warning
```
"properties": {
    "placeholder": "Trees and woodland in the UK are generally safe places, but you should take care."
}
```

Decision Tree
```
"properties": {
    "filename": "decision-tree.json"
}
```

