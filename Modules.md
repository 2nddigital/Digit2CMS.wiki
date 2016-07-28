# Modules

Modules are the building blocks of a website. Every module directory contains a `module.json` file.
This file contains all information needed for the system to load and render the module.

## Example:

    {
      "name": "listitem",
      "script": "listitem.js",
      "content": "listitem.data",
      "extends": "block",
      "properties": [
        {
          "name": "image",
          "type": "url"
        },
        {
          "name": "items",
          "type": "number"
        },
        {
          "name": "description",
          "type": "inline-text"
        },
        {
          "name": "height",
          "type": "dimension"
        }
      ],
      "containers": [
        {
          "id": "content",
          "supports": ["text"],
          "size": 0
        }
      ]
    }
