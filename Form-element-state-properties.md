## Goal
Each form element has a magnitude of ways to be decorated. Some of it's attributes are based on it's type and some of them are general. The goal of this section is to provide a list of all possible static properties for a single form elements.

## General rule
Each form presented in this library contains prop named _**formElements**_ accepting an _**array of objects**_. Each of those objects is responsible for a single form input field's state and behavior. This section covers the state aspect of input fields.

## Example

In order to understand how to use formElements in each of the forms, please proceed with an [existing example](https://github.com/lukelukic/vuetify-automatic-forms/wiki/Simple-example).

## Form elements and their properties

There are general properties, applicable to all input elements, and there are some properties which are component-specific. First, we will cover general ones, and then, we're proceed with the specifics.

### General properties

#### key
This is the only required attribute. It is used for input element identification as well as model binding. After submit, the resulting form object will contain properties based on the **key** properties defined on each of the input elements. 

Example:
```js
{ 
  formElements: [
      { key : 'username' },
      { key : 'password', type: 'password' },
  ]
}
// after submit, when user types in his/hers username and password, the resulting object will be in this format:
{
   username: 'john',
   password: 'Doe123'
}
```
This form object creation and rendering is accomplished using the _**key**_ property.

#### component
**Type:** **String**

Used to: Determine the actual component being used to represent form element. If not defined, defaults to **v-text-field**.

Example: 
```js
{
    key: 'jobDescription',
    component: 'v-textarea'
}
```

#### color
**Type:** **String**

Used to: Override the default color or color defined on form level. Affects only field it's defined for.

#### hint
**Type**: **String**

**Used to:** Further explain the intention of an input field.

#### label
**Type**: **String**

**Used to:** Define field level label. If not used, sentence cased value of **key** property will be used.

#### rules
**Type**: **String**

**Used to:** Define field level validation. VeeValidate library is used to achieve validation.

#### cols
**Type**: **Number**

**Used to:** Define field level width based on relative 12-column grid structure. 

### v-text-field specific properties

This section investigates properties specific to **v-text-field** component.

#### type
Used to further specialize text field. Available values are: 'password', 'number', 'text'



