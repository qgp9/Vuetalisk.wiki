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

| option    | descriptions |
| --------- | ------------ |
| type      | Only 3 types are possible; page, data, file
| path      | entry directory uncer `source_dir` |
| list      | URL of default colletion. If you don't set this or set as false, List will not be generated |



```yaml
source_dir: site
target_dir: dist
api_point: api  
basename:        /        
permalink:       /:year/:month/:day/:slug
extensions:      
  .md:       true
  .markdown: true
  .json:     true
  .html:     true
excludes:        
  .git:       true  
  .gitignore: true
taxonomy:           

```
