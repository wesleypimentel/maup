# Exemplo de cabeçalho MAUP em arquivo

[Read in English](file-header.example.md)

Um arquivo pode declarar o próprio destino, versão e finalidade em um comentário de cabeçalho. Essa é uma das formas de declaração de destino permitidas pela especificação; uma entrada no manifesto ou a árvore de pastas do pacote são igualmente válidas. Cabeçalhos não são obrigatórios em arquivos legados para começar a adotar o MAUP: caminho e hash bastam.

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

Com os cabeçalhos no lugar, arquivos soltos em um pacote podem ser distribuídos para os destinos declarados pelo aplicador, mesmo quando o pacote não preserva a árvore de pastas. Destinos fora da raiz da aplicação são inválidos e devem ser recusados.
