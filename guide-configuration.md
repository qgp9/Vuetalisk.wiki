## default configuration 
https://github.com/qgp9/Vuetalisk/blob/master/src/config-default.js

## Site options
| option        | defaults           | descriptions  |
| ------------- |:-------------:| -----:|
| source_dir    | site          | A directory of site source  |
| target_dir    | dist          | A directory to write output |
| api_point     | api           | api directory under `target_dir` |
| basename      | /             | not used by Vuetalisk. but maybe for Vue |
| permalink     | /:year/:month/:day:/slug | URL formant |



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
