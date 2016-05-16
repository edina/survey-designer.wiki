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