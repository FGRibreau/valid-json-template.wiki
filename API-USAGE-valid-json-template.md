# Welcome to the valid-json-template wiki!

**API USAGE : valid-json-template**

**_Template JSON Object_**

`var myTemplate = {`
  `"user": {`
    `"age": "{{ age.computed }}",`
    `"biography": "{{ biography }}",`
    `"hasBlueEyes": "{{ eyes.areBlue }}",`
  `}`
`};`

**_Test Data_**

`var myData = {`
  `"biography": "Hello world, 42.",`
  `"age":{`
    `"computed": 25`
  `},`
  `"eyes":{`
    `"areBlue": true`
  `}`
`}`

`function(Template)(Data)`

**Example**

`function(JSON.stringify(myTemplate))(myData))` 

would return following output

`{`
  `"user": {`
    `"age": 25,`
    `"biography": "Hello world, 42.",`
    `"hasBlueEyes": true`
  `}`
`}`