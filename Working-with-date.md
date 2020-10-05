Although you can use vuetify built in date picker, we found it to be impractical because it's division from time picker. We don't say it is not good, it just did not server most of our use cases.

Because of that, we've leaned towards an component called [VueCtkDateTimePicker](https://github.com/chronotruck/vue-ctk-date-time-picker), huge thanks to [chronotruck](https://github.com/chronotruck) 🥇 👍 

Example:
```js
<template>
  <v-row>
      <v-col cols="7" offset="2">
          <CrudForm :formElements="elements" endpoint="http://somedomain.com/endpoint" />
      </v-col>
  </v-row>
</template>

<script>
export default {
    data() {
        return {
            elements: [
                {
                    key: 'createdAt',
                    component: 'datepicker',
                    props: {
                        locale: 'sr'
                    },
                    clearable: true,
                    cols: 3
                }
            ]
        }
    }
}
</script>

```