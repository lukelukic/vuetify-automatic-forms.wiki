## Registration form

In this example we're going to build a simple registration form which is going to send a POST request to some arbitrary backend endpoint.
To do so, we're making _**Register.vue**_ component.

Register.vue 
```js
<template>
  <v-row>
      <v-col cols="4" offset="4">
          <CrudForm :formElements="formElements" type="insert" endpoint="http://ourdomain.com/register"/>
      </v-col>
  </v-row>
</template>

<script>
import { CrudForm } from 'vuetify-automatic-forms';
export default {
    components : {
        CrudForm
    },
    data() {
        return {
            formElements: [
                {
                    key: 'firstName',
                    rules: 'required',
                    cols: 6
                },
                {
                    key: 'lastName',
                    rules: 'required',
                    cols: 6
                },
                {
                    key: 'email',
                    rules: 'required|email',
                },
                {
                    key: 'password',
                    type: 'password',
                    rules: 'required|min:8'
                },
                {
                    key: 'username',
                    rules: 'required|min:4'
                }
            ]
        }
    }
}
</script>
```

The resulting component would look something like the following:

![RegisterForm](https://i.ibb.co/1GJxCYJ/image.png)

When user clicks submit, form is **validated** and, if valid, POST request containing object obtained from user input is sent to **http://ourdomain.com/register**. Request should look something like this:

POST http://ourdomain.com/register
```json
{
    "firstName": "John",
    "lastName": "Doe",
    "email": "johndoe@gmail.com",
    "password": "Pass123",
    "username": "john_d"
}
```