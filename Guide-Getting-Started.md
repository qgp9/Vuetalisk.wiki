* [Install](#install)
* [Set up](#set-up)
* [Site, blog, pages, data, static](#site-blog-pages-data-static)
* [Add Blog posts](#add-blog-posts)
* [Build](#build)
* [Deploy](#deploy)

# Install

We have [vuetalist-nuxt starter temlpate](https://github.com/qgp9/vuetalisk-nuxt)! Let's go with this.

```
vue init qgp9/vuetalisk-nuxt my-project
cd my-project
npm install # or yarn install
```

Since Vuetalisk provides build command, good to install it globally or just `npx`
```
npm install -g vuetalisk
vuetalisk -h
vuetalisk build --all

# or by npx
npx vuetalisk -h
npx vuetalisk build -all

# or locally
./node_modules/vuetalisk/bin/vuetalisk -h
./node_modules/vuetalisk/bin/vuetalisk build -all

```

# Set up

## Configruation
vuetalisk-nuxt starter template conains a simple `_config.yml` for pages, blog posts, data, static files
```yaml
strategy: nuxt
collections:
  blog:
    type: page
    path: _blog
    permalink: /blog/:year/:month/:day/:slug
    list: /blog/list
```
This config file is too simple, but Vuetalisk merges this with default configurations.

An actual config after merging is [something like this](https://gist.github.com/qgp9/75e59b3ca54f061e61d6512d64766f74)

If you are familar with Jekyll or Hexo, configurations in the link may be quite straightforward.

# site, blog, pages, data, static
As default configurations, all pages, blog posts and files are located under `site` directory

## Directory structure and Collections
For Vuetalisk, every pages, posts, files belongs to their collection.

With *current* configuration, you have 4 collections, pages, data, static, blog.

Vuetalisk ignores every files/directories begins with underbar('_') except collection entry point(path)

Under `site` which is `source_dir`
* `.` : `pages` collection which indicates usual pages like `index.md`, `about.md` or `guide.md`. 
* `_blog`: `blog` collection. Simillar as posts of Jekyll
* `_static`: `static` collection. It can contain any type of files; image, css, whatever
* `_data`: `data` collection. You can put `.js`, `.json`, `.yaml`, `.toml` files here, and access later
```
site
├── _blog
│   ├── 2012-02-06-whats-jekyll.md
│   ├── 2012-02-07-example-content.md
│   └── 2013-12-28-introducing-hyde.md
├── _data
│   ├── menu.yml
│   └── package.json
├── _static
│   ├── css
│   │   ├── hyde.css
│   │   ├── poole.css
│   │   └── syntax.css
│   ├── favicon.ico
│   └── imgs
│       ├── logo.png
│       └── vuetalisk-basic-idea.svg
├── about.md
└── index.md
```

# Add Blog posts
Already you know, pages are under `site` directory, and blog posts are under `site/_blog`.
There is no big differences between pages and blog posts, even both are treated as type `page` internally.
Nested directories, file names are also handled by `url-handler` as your `permalink` configuration.

## file name
As defaults, Vuetalisk support 3 types of filename formats.
* (year)-(month)-(day)-(slug).(ext)
  * ex) 2017-02-12-my-blog-post.md
* (order).(slug).(ext)
  * ex) 01.guide-getting-started.md
* (slug).(ext)
  * ex) index.md style.css

All information will be populated and later `url-handler` decide an actual URL based on those information and a front-matter. front-matter has priority.

Let's make an blog post named `2017-08-01-hello-vuetalisk.md` under `site/_blog`

## Front-matter
Like Jekyll/Hexo, Vuetalisk use a front-matter with `YAML` and `TOML`.
```markdown
---
title: Hello Vuetalisk
description: A first blog post with Vuetalisk
---

Hello [Vuetalisk](https://github.com/qgp9/Vuetalisk),
This is my first blog post with you.

```
# Build Site
## Dev mode
Simply use Vuetalisk command
```
npx vuetalisk dev -n
```
Then Vuetalisk will compile your site, also compile Nuxt library and launch server on `http://127.0.0.1:3000`

## Production build
Again use Vuetalisk command
```
npx vuetalisk build -a
```

Then full static API and site will be published to `dist` directory.

# Depoly
You can deploy a dist directory to github page, netlify, surge, firebase or any other hosting service
For example,
```
npm i -g surge
surge dist
```




