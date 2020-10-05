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

#### offset

#### cols
**Type**: **Number**

**Used to:** Define field level offset based on relative 12-column grid structure. 

### v-select and v-autocomplete
Both **v-select** and **v-autocomplete** work very similarly. In order to work, besides **key** property, they must have defined dataSource. 

The dataSource property is highly configurable, but the general idea is that it can be either:
1. Array of local objects
2. Api call
3. Function that does complex work and returns an array of objects

Detailed explanation:
1. Array of local objects

This is the most basic usage. Just provide an array of objects containing **text** and **value** properties and you're good to go.
Example:

```js
{
    key : 'users',
    component: 'v-autocomplete',
    dataSource: [
        { text: 'John Doe', value: 1 }, { text: 'Jane Doe', value: 2 } 
    ]
}
```
It will result in a dropdown containing two objects.

2. Api call

Most of the time, our dropdowns are going to be populated with an array of values from some API endpoint. To populate your dropdown from an API as a datasource, dataSource property must be **object** containing the following properties:

* **endpoint** (required) - an actual API endpoint
* **textProperty** (optional, default: **name**) - property of an API returned object which is going to be displayed to the end user
* **valueProperty** (optional, default: **id**) - property of an API returned object which is going to serve as a value holder
* **method** (optional, default: **GET**) - AJAX request method
* **dataProperty** (String, optional) - property of an API returned object holding the data that is going to be displayed on UI. If not used, it is expected that the root level response object holds the response data. 
* **dataFn** (Function, optional) - function that will be called upon successfull AJAX request to further process the data

Example 1:
```js
{
    key : 'posts',
    component: 'v-autocomplete',
    dataSource: {
        endpoint: "https://jsonplaceholder.typicode.com/posts",
        textProperty: "title",
        valueProperty: "id"
    },
}
```
Example 2:
```js
{
    dataSource: {
        endpoint: "http://localhost:5000/api/categories",
        dataFn: function(data) {
            return data.data.items
        }
    }
}
```
```
Example 3:
```js
{
    dataSource: {
        endpoint: "http://localhost:5000/api/categories",
        dataProperty: "data.items"
    }
}
```

3. Function

Sometimes, there is a somewhat complex way of defining a datasource. It can be a mix of several API endpoints or some complex data extraction. In order to support that scenario, there is a third option for a dataSource - a **function**. In order to work, provided function must return an array of objects, each containing **text** and **value** properties.

```js
{
    key : 'posts',
    component: 'v-autocomplete',
    dataSource: function() {
        let items = []
        $.ajax({
            async: false,
            url: "https://jsonplaceholder.typicode.com/posts",
            success: function(data) {
                items = data.map(x => {
                    return {
                       text: x.title,
                       value: x.id
                    }
                })
            }
       })
       return items
    }
}
```

