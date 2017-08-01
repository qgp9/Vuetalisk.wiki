* [Default configuration](#default-configuration)
* [Site Options](#site-options)
* [Collection](#collection)
* [Build](#build)
* [Custom options](#custom-options)
* [Site.json Config.js](#sitejson-configjs)

## default configuration 
https://github.com/qgp9/Vuetalisk/blob/master/src/config-default.js

## Site options
| option        | defaults           | descriptions  |
| ------------- |:-------------:| :-----|
| source_dir    | site          | A directory of site source  |
| target_dir    | dist          | A directory to write output |
| api_point     | api           | api directory under `target_dir` |
| basename      | /             | not used by Vuetalisk. but maybe for Vue |
| permalink     | /:year/:month/:day:/slug | URL formant |
| extensions    | .md .markdown .json .html | |
| excludes      | .git .gitignore | |


## Collection
For Vuetalisk, every files belongs to certain collection. In other words, every things are collections.

Every site options can be replaced in each collection, even though their usage is up to plugins.
`permalink`, `extensions`, `excludes` are surely used with a collection's first.

| option    | descriptions |
| --------- | ------------ |
| type      | Only 3 types are possible; page, data, file
| path      | entry directory uncer `source_dir` |
| list      | URL of default colletion. If you don't set this or set as false, List will not be generated |
| permalink extension excludes | replace site variable |
| sort, pagination, archive | TODO | 

## Build
Some Development options. This options is written into `site.json` while a development mode but not written in a production build 

| option        | defaults           | descriptions  |
| ------------- |:-------------:| :-----|
| protocol host port | http, 127.0.0.1, 3001 | |

While dev or build, Vuetalisk use separated server from vue/nuxt to serve API and static files.
These information is for that.

## Custom options

## `.site.json`, `.config.js`