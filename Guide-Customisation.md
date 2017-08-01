# Customization

## Advanced configuration
Even though you can do as you want with a Vutalisk class, to communicate with Vutalisk-cli you better use `vuetalisk.config.js`. Once you put a `vuetalisk.config.js` on a project-root, Vuetalisk-cli doesn't look at `_config.yml` but directly use `vuetalisk.config.js`

In real, if `vuetalisk.conf.js` isn't on a project-root, Vuetalisk-cli use a default [`vuetalisk.config.js`](https://github.com/qgp9/Vuetalisk/blob/master/defaults/vuetalisk.config.js) and it reads `_config.yml` again.

In short, The searching order of a configuration file by Vuetalisk-cli is
* vuetalisk.config.js
* _config.js
* _config.json
* _config.yaml
* _config.yml
* _cofig.toml
* _cofig.tml

## Basic usage of Vuetalisk class
A basic usage of vuetalisk is like next. Since the official `vuetalisk.config.js` has a some predefined format to communicate with Vuetalisk-cli, better to follow it, but let's see first a more basic form which is some different from the official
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

## [`vuetalisk.config.js`](https://github.com/qgp9/Vuetalisk/blob/master/defaults/vuetalisk.config.js)
In the official format, `vuetalisk.config.js` needs to export 3 functions `config`, `init`, `buildApi`, `buildPage` which returns Vuetalisk instance without any invoking of `run()`

* config : Used to get merged/normalized configuraton
* init : Used to get store information
* buildApi : To build API. Vuetalisk-cli will invoke `buildApi().run(options)`
* buildPage : To build and install Pages(Html by Vue or Nuxt). Vuetalisk-cli will invoke `buildPage().run(options)`

From `config` to `buildApi`, those configurations and processes are entirely not related with Vue/Nuxt.
They just read `source_dir` by collections and write static API and static files to `target_dir`.

But `buildPage` is really do build Vue/Nuxt libraries, render Htmls and put them into `target_dir`
Currently only `nuxt-generator` is available but `vue-spa-history-generator` and `vue-spa-hash-generator` are also coming.

## Example
```js
// Vuetalisk Class
const Vuetalisk = require('vuetalisk')

// Instead of config-loader, you can use just a filename or object which contains options 
const _config = require('vuetalisk/config-loader').find()

/**
 * Configuration function
 * @return {Vuetalisk}
 */
const config = () =>
  (new Vuetalisk)
    .setRoot('.')
    .configure(_config)

/**
 * Init function. `config()` should be invoked in the beginning
 * @return {Vuetalisk}
 */
const init = () => 
  config()
    .useStore('store', '.store.json')

/**
 * Build API. scan collections, process items/lists, Write API, remove deleted files
 * `init()` should be invoked in the beginning
 * @return {Vuetalisk}
 */
const buildApi = () =>
  init()
    .use('file-loader')
    .use('frontmatter')
    .use('filename-handler')
    .use('url-handler')
    .use('data-handler')
    .use('list-handler')
    .use('api-writer')
    .use('static-handler')
    .use('cleaner')

/**
 * Build Vue/Nuxt, Pages.
 * `init()` should be invoked in the beginning
 * @return {Vuetalisk}
 */
const buildPage = () =>
  init()
    .use('nuxt-generator')

/**
 * export
 * config, init, buildApi, buildPage are mandatory
 */ 
module.exports = {config, init, buildApi, buildPage, _config}
```

### TIP
If you use a config object inside `vuetalisk.config.js`, you don't need an additional `_config.yml` file.
```js
```js
// Vuetalisk Class
const Vuetalisk = require('vuetalisk')

const _config = {
  strategy: 'nuxt',
  collections: {
    blog: {
      type: 'page',
      path: '_blog',
      permalink: '/blog/:year/:month/:day/:slug',
      list: '/blog/list'
    }
  }
}

/**
 * Configuration function
 * @return {Vuetalisk}
 */
const config = () =>
  (new Vuetalisk)
    .setRoot('.')
    .configure(_config)

...
...
```