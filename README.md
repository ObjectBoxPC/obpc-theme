# OBPC Theme

This is the [Hugo](https://gohugo.io/) theme for [my personal website](https://objectboxpc.name/). The code is available for others to use and adapt, but note that customization is not a high priority.

## Requirements

* Hugo v0.158.0 or later
* NPM (workaround available for environments without Node)

## Installation

1. Download/clone the theme to the `themes` directory of your project
2. Add the theme to your project as usual (set the `theme` configuration option or add a module import)
3. Run `hugo mod npm pack`
4. Run `npm install`

### No-NPM Workaround

This theme uses NPM to install Pure.css. If you don't have NPM and are willing to update Pure.css manually, you can use this alternative procedure (this replaces steps 3 and 4 of the installation):

1. [Download Pure.css](https://github.com/pure-css/pure/releases/tag/v3.1.0)
2. Unpack the contents of `pure/[version]` in the archive to `assets/purecss/build` in your Hugo project (make sure the CSS files are directly under `build`)

## Usage

The included archetypes demonstrate the functionality available for individual pages.

## Customization

There are a few methods for customization.

* **Custom CSS styles**: Add custom styles to `assets/custom-styles.css`
* **Logo**: Add a logo to `assets/logo.png` (or any other file extension); the logo will be used on the home page and for the favicon
* **Date format**: Set the `dateFormat` parameter in project configuration to set the format used for dates on individual pages (refer to [Hugo documentation](https://gohugo.io/functions/time/format/) for possible values)

## Type-Specific Taxonomies

For categories and tags, this theme uses taxonomies based on the [content type](https://gohugo.io/quick-reference/glossary/#content-type) of the page. Pages with a content type of `page` (including pages in the top-level content directory) use Hugo's default `categores` and `tags` taxonomies.

For example, if your blog posts are all under a `blog` directory, then the taxonomies will be called `blog/categories` and `blog/tags`.

(The following examples use TOML. Adjust the syntax if you are using YAML or JSON.)

In project configuration:

```
[taxonomies]
blog_category = "blog/categories"
blog_tag = "blog/tags"
```

In front matter:

```
"blog/categories" = ["personal"]
"blog/tags" = ["travel", "photos"]
```

If you want to avoid this and use only the default `categories` and `tags` taxonomies, you can do one of the following:

* Place the content files in the top-level content directory (and optionally [customize the URLs in configuration](https://gohugo.io/configuration/permalinks/))
* Set the content type to `page` in front matter (`type` field)
* Override the `_partials/page-metadata.html` template

## License

This theme is available under the MIT License. Refer to `LICENSE.txt` for details.