A basic default `_config.yml` with `qgp9/vuetalisk-nuxt` template is
```yaml
strategy: nuxt
collections:
  blog:
    type: page
    path: _blog
    permalink: /blog/:year/:month/:day/:slug
    list: /blog/list
```

This configuration is merged with [config-default.js](https://github.com/qgp9/Vuetalisk/blob/master/src/config-default.js), and in the end, something like this

```yaml
strategy:        nuxt
source_dir:      site
target_dir:      dist
api_point:       api
basename:        /
permalink:       /:year/:month/:day/:slug
extensions: [".md", ".markdown", ".json", ".html"]
collections: 
  pages: 
    type:      page
    path:      .
    permalink: /:path
    list:      /pages/list
  data: 
    type:       data
    path:       _data
    permalink:  /:path
    list:       /data/list
    extensions: [".js", ".json", ".yml", ".yaml", ".tml", ".toml"]
  static: 
    type:       file
    extensions: ["*"]
    path:       _static
    permalink:  /:path
  blog: 
    type:      page
    path:      _blog
    permalink: /blog/:year/:month/:day/:slug
    list:      /blog/list
build: 
  protocal: http
  host:     127.0.0.1
  port:     3001
```