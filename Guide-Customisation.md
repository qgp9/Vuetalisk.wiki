# Customization

## [`vuetalisk.conf.js`](https://github.com/qgp9/Vuetalisk/blob/master/defaults/vuetalisk.config.js)

Even though you can do as you want with Vutalisk class, to communicate with Vutalisk-cli you better use `vuetalisk.conf.js`. Once you put a `vuetalisk.conf.js` on a project-root, Vuetalisk-cli doesn't look at `_config.yml` but directly use `vuetalisk.conf.js`

In real, if `vuetalisk.conf.js` isn't on a project-root, Vuetalisk-cli use a default [`vuetalisk.conf.js`](https://github.com/qgp9/Vuetalisk/blob/master/defaults/vuetalisk.config.js) and it reads `_config.yml` again.


