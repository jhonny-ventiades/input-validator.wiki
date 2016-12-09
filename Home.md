# Input Jvalidator
## Description
Input Jvalidator allow you to validate your inputs on real time, prevent to add characters in input numbers for example.

## Install
Use bower

bower install input-jvalidator -g


## How to use
Include the attribute in your input (**validator**):
Example:

<input type="text" value="0" validator="string" />

the values for this attribute will be:
* string
* number
* integerNumber (dont allow dots)

Also you will include a long of characters for your input (**validator-long**)
Example:

<input type="text" value="0" validator-long="10" />

this value should be an number

