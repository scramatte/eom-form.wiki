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
### icon fonts 
 
from you linux shell into root of your vue app project, copy whole vendor folder to public 

```
cp -r ../node_modules/eom-form/public/vendor ./public
```

finally edit index.html to load icon fonts

```html
<head>
    ...
    <!-- Icons. Uncomment required icon fonts -->
    <link rel="stylesheet" href="<%= BASE_URL %>vendor/fonts/fontawesome.css">
    <link rel="stylesheet" href="<%= BASE_URL %>vendor/fonts/ionicons.css">
    ...
</head>
```

### Running our Development server

```
   npm run serve
```

