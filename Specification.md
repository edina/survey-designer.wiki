This documents the JSON based survey format that is compliant with COBWEB and Crowd Survey project.

### Survey

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| title | string | true | The title of the form |
| [geoms](#geoms) | array | true | Supported geometries |
| [recordLayout](#record-layout) | object | false | Fields to be displayed in records list. **Partially implemented**. Currently this defines which field is used as record title in records list. |
| [layout](#layout) | object | false | Pages and sections in record edit workflow. **Not implemented**. |
| [fields](#fields) | object | true | Fields to be populated in record |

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
Supported geometries in record.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| geoms | array | true | The supported values are point, line, polygon, bbox |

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
Defines which fields to be included on the records list in the mobile app e.g. text only or text and image or text description and image etc. **Partially implemented**. Currently this defines which field is used as record title in records list.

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
Pages and sections in record edit workflow. **Not yet implemented**

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| elements | array | true | |

```
"layout": {
    "elements": [<section>, <section>]
}

```

### Section
Defines fields in a record page edit.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| type | string | true | values: section (is this necessary?) |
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
Defines all fields that are part of the survey.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| [fields](#field) | array | true | an array of fields |

Example:
```
"fields": [<field>, <field>]
```

### Field
Defines a single control in the survey.

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| id | string | true | |
| type | string | true | values: text, textarea, radio, checkbox, select, image, dtree, audio, warning, static-image |
| label | string | true | description or question of the survey |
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

| Name | Type | Mandatory | Control Type | Notes |
| :---- | :---- | :---- | :---- | :---- |
| other | boolean | true | Checkbox, Radio | Used by radio, checkbox. |
| options | array | true | Checkbox, Radio, Select |  |
| filename | string | true | Decision Tree | |
| step | integer | true | Range | |
| min | integer | true | Range | |
| max | integer | true | Range | |
| prefix | string | false | Text | the default base name for records |
| placeholder | string | false | Text, Textarea | |
| max-chars | integer | false | Text | maximum number of characters in a field |
| [visibility](#visibility) | object | false | By all | Make this field visible when a previous answer has been selected. |
| blur | integer | false | Image | The blur check threshold value for image sharpness, the higher the value the sharper the image. If 0 blur check is not performed. |
| los | boolean | false | Image | enable line of sight check |
| multi-image | boolean | false | Image | Can multiple images be associated with a record? |
| image-caption | {src: `string` } | false | Textarea, Static Image | Defines an object with a relative path to an image through src
| caption | string | false | static-image | Describes the image that the type displays |
####Examples:

#####Text:
```
"properties": {
    "prefix": "record",
    "placeholder": "Place default text here (if any)",
    "max-chars": "30"
}
```

#####Textarea:
```
"properties": {
    "placeholder": "(management actions, policy changes etc). Description and importance."
}
```

#####Range: 
```
"properties": {
    "step": "0.1",
    "min": "0",
    "max": "10"
}
```

#####Radio:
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

#####Checkbox:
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

#####Select:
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

#####Image
```
"properties": {
    "los": false,
    "multi-image": true,
    "blur": 100
}
```

#####Warning
```
"properties": {
    "placeholder": "Trees and woodland in the UK are generally safe places, but you should take care."
}
```

#####Decision Tree
```
"properties": {
    "filename": "decision-tree.json"
}
```

#####Static image
Static image type describes a label, an image and its description. This type may be useful for defining information questions with an image.
```
"properties": {
    "imageCaption": {"src": "cats_on_wall.jpg"},
    "caption": "This is the caption"
}
```

### Visibility
This field will become visble when a certain criteria is met
 The fields that can be selected are Range, Checkbox, Radio, Select. The comparators are:
* equal
* notEqual
* greaterThan
* smallerThan

Any field can be hidden.

Example:
```
"visibility": {
    "id": "radio-2",
    "rule": "equal",
    "answers": ["No"]
}
```
which is translated to:
The field that includes this visibility rule is hidden until the time that the user selects option No on field radio-2.