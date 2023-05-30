## Setup for MKDocs

MKDocs is a fast, simple static site generator geared towards building project documentation. It uses Markdown files and converts them into a browsable HTML site. 

### Installation
Install MKDocs using pip:

`pip install mkdocs`

You can then build the site with:

`mkdocs build`

and deploy locally with:

`mkdocs serve`

---

## Customizing MKDocs

MKDocs can be customized extensively via themes and plugins. 

### Using Themes

Specify the theme in the `mkdocs.yml` file.

```
theme:
  name: 'material'
```

Apart from using the pre-built themes, you can create a custom theme. To do so, you define your own set of templates and assets in a directory and specify the path to this directory in your `mkdocs.yml` file:

```
theme:
  name: 'custom'
  custom_dir: 'path/to/your/theme/directory'
```

Note: When creating a custom theme, you might want to inherit from an existing theme to not have to create everything from scratch. Jinja2, the template engine used by MKDocs, supports template inheritance.

### Using Plugins

Plugins can be used to add functionality to your MKDocs site. First, install the plugin you want to use. For example, to install the `mkdocs-awesome-pages-plugin`, you would use pip:

```
pip install mkdocs-awesome-pages-plugin`
```

Then, add it to the plugins section of your `mkdocs.yml` file:

```
plugins:
  - search
  - awesome-pages
```

### Using Markdown Extensions

Markdown extensions allow you to add extra features to the Markdown used in your MKDocs site. Some extensions come with Python Markdown and are available by default, others can be installed.

One commonly used extension is `codehilite`, which adds syntax highlighting to code blocks. Here's how you can enable it:

```
markdown_extensions:
  - codehilite
```

---

## Custom Theme with Jinja2 Templating and Custom HTML Partials

MKDocs uses the Jinja2 templating system, which allows for easy customization of themes. You can create an `overrides` directory in the root of your project and place your customized templates there.

For example, you could have a `main.html` in your `overrides` folder, which would override the `main.html` of the base theme. 

Here's an example of a `main.html` file:

```
{% extends "base.html" %}

{% block extrahead %}
{{ super() }} <!-- Includes the content of the 'extrahead' block from base.html -->
<!-- Your custom CSS -->
<link rel="stylesheet" href="stylesheets/custom.css">
{% endblock %}

{% block extrascripts %}
{{ super() }} 
<!-- Your custom JavaScript -->
<script src="js/custom.js"></script>
{% endblock %}
```

Within the `overrides` directory, you can also create a `partials` directory to hold your custom HTML partials. Here's an example of a custom HTML partial for a table of contents button:

```
<button class="md-header__button md-icon" id="toc-button">
  {% include ".icons/material/table-of-contents" ~ ".svg" %}
</button>
```

To use this partial in your main HTML file, you'd use the `{% include %}` directive with the path to your partial:

```
{% extends "base.html" %}

{% block header %}
{{ super() }}
{% include "partials/toc-button.html" %}
{% endblock %}
```

In addition to using `super()`, you can also include custom HTML partials directly in your Jinja2 templates. Partials are snippets of reusable code that you can include in multiple templates.

Here's how you can include a custom HTML partial in your header.html file:

```
<!-- Toc menu button -->
{% include "partials/toc-drawer-button.html" %}

<!-- Right-side drawer -->
{% include "partials/toc-drawer.html" %}
```

In this case, two custom HTML partials (`toc-drawer-button.html` and `toc-drawer.html`) are included directly in the `header.html` file. This makes these elements available in the header of every page of your MKDocs site.

In general, you'll want to use `{% include %}` to add custom HTML partials to your templates, and `{{ super() }}` to inherit content from parent templates while adding custom content.

---

## Loading Custom CSS and JavaScript

You can include custom CSS and JavaScript files in your MKDocs project to further customize the appearance and behavior of your site. The process involves updating your MKDocs configuration file (`mkdocs.yml`) and adding the appropriate files to your project.

### Custom CSS
To load custom CSS, you first need to create a CSS file in your project. For example, you might create a file named `stylesheets/tocDrawer`.css. Then, you include this file in your `mkdocs.yml`:

```
extra_css:
  - stylesheets/tocDrawer.css
```

Here's an example of what `tocDrawer.css` might look like:

```
.md-drawer {
  position: fixed;
  right: 0;
  top: 0;
  bottom: 0;
  width: auto;
  overflow-y: auto;
  background-color: white;
  transform: translateX(100%);
  transition: transform 0.3s ease-in-out;
  list-style-type: none;
  z-index: 9998;
}
```

### Custom JavaScript

Including custom JavaScript works similarly. First, create a JavaScript file in your project. You might name it `js/tocDrawer.js`. Then, include this file in your `mkdocs.yml`:

```
extra_javascript:
  - js/tocDrawer.js
```

Here's an example of what `tocDrawer.js` might contain:

```
document.addEventListener('DOMContentLoaded', function() {
    const tocButton = document.getElementById('toc-button');
    const tocDrawer = document.getElementById('toc-drawer');

    tocButton.addEventListener('click', function(e) {
        tocDrawer.classList.toggle('md-drawer--open');
        e.stopPropagation();
    });

    document.addEventListener('click', function(e) {
        if (!tocDrawer.contains(e.target) && !tocButton.contains(event.target)) {
            tocDrawer.classList.remove('md-drawer--open');
        }
    })
});
```

By specifying your CSS and JavaScript files in the `extra_css` and `extra_javascript` sections of your `mkdocs.yml` file respectively, you tell MKDocs to include these files in the output when it builds your site. This allows you to add custom styles and behaviors to your MKDocs site.

*Don't forget to load them in your `main.html` as referenced above!*

---

## Using custom properties from MKDocs Material Theme

MKDocs, in conjunction with the Material theme, provides a number of custom properties that can be used within your HTML files to dynamically generate content. One such property is `{{page.toc}}`, which represents the table of contents for the current page.

Here's an example code snippet I'm using for the TOC drawer.

```
{% for toc_item in page.toc %}
<div id="toc-header">
  Table of Contents
</div>
<a href="{{ toc_item.url }}" class="md-nav__link" style="padding-left: 0.3rem">
  {{ toc_item.title }}
</a>
  <li class="md-nav__item">
    {% if toc_item.children %}
      <nav class="md-nav" aria-label="{{ toc_item.title }}">
        <ul class="md-nav__list">
          {% for toc_item in toc_item.children %}
            {% include "partials/toc-item.html" %}
          {% endfor %}
        </ul>
      </nav>
    {% endif %}
  </li>
{% endfor %}
```

This code does the following:

1. It starts a loop over each item in the table of contents (`{% for toc_item in page.toc %}`).
2. For each item, it generates a link (`<a href="{{ toc_item.url }}" ...>{{ toc_item.title }}</a>`), where `{{ toc_item.url }}` is the URL for the section of the page and `{{ toc_item.title }}` is the title of the section.
3. If the current item has children (i.e., subsections), it starts a new navigation list and loops over the children, including a partial HTML file for each child (`{% include "partials/toc-item.html" %}`).

---

### A few more examples:

`{{ page.content }}`: This property contains the main content of the page, rendered from your Markdown files. You could use it to include the main content in a custom HTML element, like so:

```
<main class="custom-content">
    {{ page.content }}
</main>
```

`{{ page.meta }}`: This property contains any meta-information defined in your Markdown files. For instance, if you have a Markdown file with the following metadata at the top:
```
---
author: Jane Doe
date: 2023-05-30
---
```
You can access these metadata in your HTML file like so:

```
<div class="meta-info">
    <p>Author: {{ page.meta.author }}</p>
    <p>Date: {{ page.meta.date }}</p>
</div>
```

`{{ nav.homepage.url }}` and `{{ nav.homepage.title }}`: These properties contain the URL and title of your site's homepage. You could use them to create a link back to the homepage:
```
<a href="{{ nav.homepage.url }}" class="homepage-link">
    {{ nav.homepage.title }}
</a>
```

You can find more information about these and other built-in properties in the [MKDocs documentation](https://www.mkdocs.org/dev-guide/themes/#page-variables) and the [Material for MKDocs documentation](https://squidfunk.github.io/mkdocs-material/customization/#jinja-templates). Remember that these properties are specific to the Material theme, so they may not be available if you're using a different theme.


