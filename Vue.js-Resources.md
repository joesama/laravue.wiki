# Vue Instance

```
import Vue from 'vue'

const app = new Vue({
  }).$mount('#app')
```

# Vue Component
```
import Register from './pages/Registration'

const app = new Vue({
  render: (h) => h(Register),
  }).$mount('#app')
```
[Registration Component](https://github.com/joesama/laravue/blob/laravue/resources/js/pages/Registration.vue)

[Login Component](https://github.com/joesama/laravue/blob/laravue/resources/js/pages/Login.vue)

[User Listing Component](https://github.com/joesama/laravue/blob/laravue/resources/js/pages/User.vue)

# Vue Router

```
import VueRouter from 'vue-router';

import routes from './routes'

Vue.use(VueRouter)

const router = new VueRouter({ 
    routes,
    mode: 'history',
    scrollBehavior (to, from, savedPosition) {
      return { x: 0, y: 0 }
    }
});

const app = new Vue({
  router,
  render: (h) => h(Register),
  }).$mount('#app')
```
[routes](https://github.com/joesama/laravue/blob/laravue/resources/js/routes.js)

# HTTP Request

```
import Axios from 'axios'
import VueAxios from 'vue-axios'
 
Vue.use(VueAxios, Axios)
```

## Usage
```
Vue.axios.get(api).then((response) => {
  console.log(response.data)
})
 
this.axios.get(api).then((response) => {
  console.log(response.data)
})
 
this.$http.get(api).then((response) => {
  console.log(response.data)
})
```