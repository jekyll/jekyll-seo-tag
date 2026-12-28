# Installing Jekyll SEO Tag

1. Add the following to your site's `Gemfile`:

  ```ruby
  gem 'jekyll-seo-tag'
  ```

2. Add the following to your site's `_config.yml`:

  ```yml
  plugins:
    - jekyll-seo-tag
  ```

If you are using a Jekyll version less than `3.5.0`, use the `gems` key instead of `plugins`.

3. Add the following right before `</head>` in your site's template(s):

<!-- {% raw %} -->
  ```liquid
  {% seo %}
  ```
<!-- {% endraw %} -->

<!-- {% raw %} -->
Jekyll SEO Tag generates a `<title>` by default. To avoid duplicate titles, remove any existing `<title>` from your layout or head include. To keep a custom title, use `{% seo title=false %}` instead of `{% seo %}`.
<!-- {% endraw %} -->
