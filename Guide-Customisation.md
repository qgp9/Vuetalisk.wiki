# Customization

## Advanced configuration
Even though you can do as you want with Vutalisk class, to communicate with Vutalisk-cli you better use `vuetalisk.conf.js`. Once you put a `vuetalisk.conf.js` on a project-root, Vuetalisk-cli doesn't look at `_config.yml` but directly use `vuetalisk.conf.js`

In real, if `vuetalisk.conf.js` isn't on a project-root, Vuetalisk-cli use a default [`vuetalisk.conf.js`](https://github.com/qgp9/Vuetalisk/blob/master/defaults/vuetalisk.config.js) and it reads `_config.yml` again.

In short, The searching order of a configuration file by Vuetalisk-cli is
* vuetalisk.conf.js
* _config.js
* _config.json
* _config.yaml
* _config.yml
* _cofig.toml
* _cofig.tml

## Basic usage of Vuetalisk class
A basic usage of vuetalisk is like next. Since the official vuetalisk.conf.js has some predefined format to communicate Vuetalisk-cli, better to follow it, but let's see first more basic form which is some different from Official
```js
const vuetal = new Vuetalisk
vuetal
  .setRoot(__dirname) # set project root
  .configure('_config.yml') # point config file. you can put just an config object also
  .useStore('store', '.store.json') # DB to keep items, and cache
  .use('file-loader') # register plugin
  .use('frontmatter')      # If string is passed, Vuetalisk will load defaults plugins with name
  .use('filename-handler') # or plugin object can be passed like
  // .use(require('vuetalisk-plugin-my-custom-plugin'))
  .use('url-handler')
  .use('data-handler')
  .use('list-handler')
  .use('api-writer')
  .use('static-handler')
  .use('cleaner') # plugin to remove deleted files, unnecessary files after build
  .run() # execute plugins by `night-train`
```

As you see, Vuetalisk is mostly just plugin executor with bits of own functionalities and you can do what you want with any custom plugin 

## [`vuetalisk.conf.js`](https://github.com/qgp9/Vuetalisk/blob/master/defaults/vuetalisk.config.js)

