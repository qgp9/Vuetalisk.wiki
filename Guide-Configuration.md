# Guide / Configuration

* [Default configuration](#default-configuration)
* [Site Options](#site-options)
* [Collection](#collection)
* [Build](#build)
* [Custom options](#custom-options)
* [Site.json Config.js](#sitejson-configjs)
* [Safety Filtering](#safety-filtering)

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

You can add any other nested options like `github` or `comment` beyond listed options for Vue. 
All options are filtered by safety rules and written into several files.
Check next section.

## `.site.json`, `.config.js`

Vuetalisk configurations are written into 3 files

| file        | location           | descriptions  |
| ------------- |:-------------:| :-----|
| .config.js    | (project_root)/.config.js | This include all options after merging, normalizing without any safety filtering. This file can be used in build time |
| .site.json    | (project_root)/.site.json | Same as `.config.js` but after safety filtering. This can be directly imported to Vue library for initial site information. Also Vuetalisk use this to trigger to build vue/nuxt library in dev mode |
| site.json | (source_dir)/(api_point)/site.json | Same contents with `.site.json`. This can be used as API |

## Safety filtering
For `.site.json` and `site.json`, Vuetalisk removes several options in security reason

Options which has one of names listed in any depth will be removed by `api-writer` plugin
* source_dir
* target_dir
* extensions
* excludes
* internal
* path
* secrets
* build