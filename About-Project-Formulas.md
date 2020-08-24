### Project Formulas

It is a set of formula that is used to specify what formula and field value is used for the device calculation.

You can get your predefined formulas that you set at the portal by calling the formulas endpoint and straight away assign the field value to it.

eg
```
predefined formula: x + y + z

so can straight away assign the value x, y and z
``` 
The expression will not be sent, only the formula name and field value 


### Enforce defined formula

By default Data API will enforce accepting only defined formula at Portal. But it can be turned off, so you can specify what formula is used when sending the project data. Just keep in mind that the formula expression is not recorded, so you will need to keep track of it for auditing or whatever reason.