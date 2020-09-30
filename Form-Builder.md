## Goal

Form builder is the core component used to handle forms. It is highly customizable and its intended to be used as a starting point for building more specialized forms with an actual behavior. Bearing that in mind, Form Builder can be taught of as an abstract component that should further be specialized.

## Props

There is a bunch of props that can be used to configure the form based on your needs. Only two of them are required and those that are not have default values.

### handleSubmit

This required property should be a function that accepts one parameter. It is a function **_form builder_** is going to call when submit button is pressed. Function input parameter is an object created from user's input. 
Example: 

```js
...
<FormBuilder :handleSubmit="submit" :formElements="elements">
...
methods: {
    submit: function(formObject) {
        console.log(formObject)
    }
}
```

### formElements

This is a required property based on which the form elements are going to be rendered. It is an object array where each object contains metadata for one form input element.

There two aspects of form elements:
1. State
2. Behavior

Form element **state** is used to define static attributes of an input element, such as key, component type, color, validation and more. To learn more about state attributes, navigate to this page.

**Behavior**, on the other hand is a set of rules about how one input element change can affect other input fields in the same form. Such changes can be show/hide, enable/disable, datasource change and more. To learn more about state attribute, navigate to this page.

### Optional Props

There is a bunch of optional props to further define the look of the form.

#### color
Color attribute of each form element, if not defined, it will default to primary. This behavior can be overrode by setting the **color** property on a specific **formElement**.

#### incommingObject
This property can be used to prefill the form with some predefined values. It's type must be **Object**. Object properties that match form element keys will be used to set the initial form values.

Example:
```js
<template>
  <v-row>
      <v-col cols="4" offset="4">
          <FormBuilder :formElements="formElements" :incommingObject="user" :handleSubmit="submit" />
      </v-col>
  </v-row>
</template>

<script>
import { FormBuilder } from 'vuetify-automatic-forms';
export default {
    components : {
        FormBuilder
    },
    data() {
        return {
            formElements: [
              {
                key: 'firstName', rules: 'required', cols: 6
              },
              {
                key: 'lastName', rules: 'required', cols: 6
              },
              {
                key: 'email'
              }
            ],
            user: {
                firstName: 'John',
                lastName: 'Doe',
                email: 'jdoe@gmail.com'
            }
        }
    },
    methods: {
        submit: function(obj) {
            console.log(obj)
        }
    }
}
</script>
``` 
**Resulting form:**

![edit](https://i.ibb.co/TbxzzKj/edit.png)


#### useCancel
Defaults to **true**. When set to false, cancel button will not be rendered. Cancel button is used to reset the form to it's initial state.

#### cancel
**Object**, used to specify the design of cancel button.

```js
{
    text : 'Cancel',
    color: 'orange'
}
```

### submit
**Object**, used to specify the design of submit button.

```js
{
    text : 'Submit',
    color: 'success'
}
```

#### additionalValidation
**Function**, used when simple validation rules are not enough and you have some inter-object dependent rules. It's called upon click on submit button, after simple rules defined on each form elements are valid. 

Signature: function(formObject)

Function should return **Object** containing validation errors you would like to be displayed to the user. Let's say there is an error with an email property, then, the response object should look like the following:
```js
function(formObject) {
    let errors = {}

    if(formObject.password.indexOf(formObject.firstName) != -1) {
        errors.password = ["First name should not be contained inside password."]
    }
    return errors
}
```
#### errors
**Object**, used to set custom form errors. It's main purpose is to integrate API validation errors in form in order for user not to be able to distinguish server validation errors from client ones. It's format should be:
```js
{
    key: ["Error 1", "Error 2"]
}
// For example, error for email and username properties should be referenced like this:
{
    email: ["Email must be unique."],
    username: ["Username should contain at least 4 characters."]
}
```
**_Make sure to use this.$set() instance method when changing errors prop in order for reactivity to take place._**
