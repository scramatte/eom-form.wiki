### Installing Vue Cli

```
   npm install -g @vue/cli
```

### Creating Our Vue project

```
   vue create my-vue-app
```

This command will download our project-related files in my-vue-app folder.

Once you run this command you will prompt with different questions.

Select the manually select features option by using your down arrow keys and hit enter.

```
Vue CLI v3.0.0
? Please pick a preset:
  default (babel, eslint)
❯ Manually select features
```

Now it will prompt with various add-ons to add in our project Use spacebar to select CSS Pre-processors then hit enter.

```
? Please pick a preset: Manually select features
? Check the features needed for your project:
 ◉ Babel
 ◯ TypeScript
 ◯ Progressive Web App (PWA) Support
 ◉ Router
 ◯ Vuex
❯◉ CSS Pre-processors
 ◉ Linter / Formatter
 ◯ Unit Testing
 ◯ E2E Testing
```
Now it will ask for choose your CSS pre-processor by using arrow keys to select your favorite preprocessor.

We will go with SCSS/SASS.
```
? Pick a CSS pre-processor (PostCSS, Autoprefixer
 and CSS Modules are supported by default): (Use arrow keys)
❯ SCSS/SASS
  LESS
  Stylus
````

## Install eom-form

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

