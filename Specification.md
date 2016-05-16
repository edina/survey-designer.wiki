This is the Survey Format that is compliant with COBWEB and Crowd Survey project. It is a JSON based format. 

### Survey

| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |
| title | string | true | The title of the form |
| geoms | array | true |  |
| recordLayout | object | false | |
| layout | object | false | |
| fields | object | true | |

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
| [fields](#user-content-field) | array | true | an array of fields |

Example:
```
"fields": [<field>, <field>]
```

### Field
| Name | Type | Mandatory | Notes |
| :---- | :---- | :---- | :---- |

