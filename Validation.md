## Vee-Validate 🥇 

As far as validation goes, we've decided to go fully with [vee-validate](https://logaretm.github.io/vee-validate/). In order to setup field level validation rules, you just need to define a **_rules_** property on each form element object you want to validate.

Also, vee-validate allows you to define your own validators, extend existing ones and performs localization in a very convenient manner. 

In order to setup vee-validate, please refer to their documentation and examples.

For a fast start, you can reuse our sample file _**vee-validate.js**_:
```js
import Vue from "vue";
import { localize } from "vee-validate";
import sr from "vee-validate/dist/locale/sr_Latin.json";
import en from "vee-validate/dist/locale/en.json";
import * as rules from 'vee-validate/dist/rules';
import { extend } from 'vee-validate';
import { setInteractionMode } from 'vee-validate';

Object.keys(rules).forEach(rule => {
  extend(rule, rules[rule]);
});

// Install English and Arabic localizations.
localize({
    en,
    sr
});

setInteractionMode('eager');

localize('en')

let LOCALE = "en";

// A simple get/set interface to manage our locale in components.
// This is not reactive, so don't create any computed properties/watchers off it.
Object.defineProperty(Vue.prototype, "locale", {
  get() {
    return LOCALE;
  },
  set(val) {
    LOCALE = val;
    localize(val);
  }
});
```

Import it in your index.js/main.js file and you're good to go!
```js
import Vue from 'vue';
import vuetify from './vuetify'
import './vee-validate'
import VueRouter from 'vue-router'
```
