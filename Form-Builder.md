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
