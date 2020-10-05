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


