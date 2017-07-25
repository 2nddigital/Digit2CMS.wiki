Modules are the building blocks of a website. Every module directory contains a `module.json` file.
This file contains all information needed for the system to load and render the module.

the module.json file can include one `content` and one `script` file. The content file contains plain-text content that is included during rendering of the project. The script file attached to the module can serve as middleware during rendering.

## Example module.json file:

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

## Example script file:

    module.exports = function(projectLink, moduleId){
      this.onPreRender = function(input){
        var srcRw = this.link.getProperty("src");
        if(srcRw !== null && srcRw.length > 0){
          this.link.setProperty("rw-src", "src=\"" + srcRw + "\"");
        }
        return input;
      };

      return this;
    };

