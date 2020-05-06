### Installing Vue Cli

```
   npm install -g @vue/cli
```

### Creating Our Vue project

```
   vue create my-vue-app
```

### Install eom-form

```
   npm install eom-form --save
```

### Edit src/main.js

```javascript
   import { BootstrapVue } from 'bootstrap-vue'
   import EomForm from 'eom-form'
   
   import 'bootstrap/dist/css/bootstrap.css'
   import 'bootstrap-vue/dist/bootstrap-vue.css'

   Vue.use(BootstrapVue)
   Vue.use(EomForm)

   Vue.config.productionTip = false

   new Vue({
     router,
     render: h => h(App)
   }).$mount('#app')
```

### Running our Development server

```
   npm run serve
```

