## CrudForm 

Crud form is a component built on top of FormBuilder to support inserts/updates via an API endpoint.

In order to compose your insert/update form, there are several required and bunch of optional props.

### Required props

* formElements - Array of form elements - same rules apply as for FromBuilder
* endpoint - **String**, url to send an Ajax request to

Example:
```js
<template>
    <CrudForm :formElements="formElements" endpoint="http://ourdomain.com/somepath"/>
</template>
<script>
import { CrudForm } from 'automatic-form-builder'

data() {
    return {
        formElements: [ { key: 'username' }, { key: 'firstName' } ]      
    }
}
</script>
```
In the example above, when user clicks submit button, the following Ajax request will be executed:

```cs
Url: "http://ourdomain.com/somepath"
Content-Type: "application/json"
Method: POST
Body: {
   username : 'john_d',
   firstName: 'John'
} 
```

If request succeeds or fails, there are the default messages displayed in the bottom right part of the page.

### Optional props

#### successFn

**Type** : **Function**, accepts 1 argument, data server returned in the HTTP Body

Executed upon successful request. Used to override default request execution success processing. When used, default success message will not be displayed.

#### errorFn

**Type** : **Function**, accepts 1 argument, axios http response instance

Executed upon unsuccessful request. Used to override default request execution error processing. When used, default error message will not be displayed. 

#### extractErrrorsFn

**Type** : **Function**, accepts 1 argument, axios http response data

Executed upon unsuccessful request. Used to adapt unsuccessful response data to appropriate validation error array in order to trigger client side validation.

**This function MUST return an object of the following format:**
CrudForm will call your function and associate form elements with errors you have provided in your error function.
```js
function(responseData) {
   // in a real world scenario, you would gather errors based on the responseData object
   return [
       { propertyName: 'price', error: 'Only non negative numbers.' }, 
       { propertyName: 'categoryId', error: 'Provided category doesnt exist.' }
   ]
}
```

#### type
**Type**: **String**, default value "insert". Accepted values are either "insert" or "update". 

When type "insert" and method prop is not used, a POST HTTP request will be executed.

When type "update", form will require prop "updateObject" to prefill itself with. On form submission, put request will be dispatched.
