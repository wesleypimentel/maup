# Example MAUP file header

[Leia em português](file-header.example.pt-BR.md)

A file may declare its own destination, version, and purpose in a header comment. This is one destination-declaration form allowed by the specification; a manifest entry or the payload folder tree are equally valid. Headers are not required in legacy files to start adopting MAUP: path and hash are enough.

PHP:

```php
<?php
/**
 * MAUP
 * Destination: inc/modules/snippets.php
 * File version: 1.31.0
 * Application version: 1.31.0
 * Description: Registers the site snippets module.
 */
```

CSS:

```css
/*
 * MAUP
 * Destination: assets/css/main.css
 * File version: 1.31.0
 * Application version: 1.31.0
 * Description: Main stylesheet for the public site.
 */
```

JavaScript:

```js
/*
 * MAUP
 * Destination: assets/js/main.js
 * File version: 1.31.0
 * Application version: 1.31.0
 * Description: Public site interactions.
 */
```

HTML:

```html
<!--
  MAUP
  Destination: templates/header.html
  File version: 1.31.0
  Application version: 1.31.0
  Description: Global page header template.
-->
```

With headers in place, loose files in a package can be distributed to their declared destinations by the applier, even when the package does not preserve the folder tree. Destinations outside the application root are invalid and must be refused.
