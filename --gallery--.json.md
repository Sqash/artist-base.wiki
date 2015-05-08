# `<<gallery>>.json`

artist-base file in brief:

    {
      "title": "<<String value for Gallery title>>",
      "description": "<<String value for Gallery description>>",
      "works": [ <<Array value detailing works displayed in the gallery via anonymous
        objects supporting "title", "image", "medium", "price", "size", and 
        "description" properties.>>
      ]
    }

## Supported attributes

- "title" :: type: String (*not mandatory*)
- "description" :: type: String (*not mandatory*)
- "works" :: type: Array (*mandatory*)

Omission of the "works" Array will have undefined results.

### "title" attribute

This must be a String value. This is what will show up in big letters as the title of the gallery.

### "description" attribute

This must be a String value. It will be displayed below the title in smaller text.

### "works" attribute

This must be an Array (comma separated values enclosed in brackets ([ and ])). The values of the array are anonymous objects with an necessary "image" attribute and optional "title", "medium", "price", "size", and "description" attributes. All supported attributes must have String values.

The "image" attribute must be the exact name of the picture you want to display. That picture must also be in the directory `app/assets/images/galleries/<<gallery>>/` for the app to find and load it.

All of "title", "medium", "price", "size", and "description" attributes are optional and will display under the image they're corresponding to in the gallery carousel. You may use these attributes in any combination you wish and the display should still be visually appealing and seamless.

Example "works" attribute:

    "works": [
      {
        "title": "Best Art Ever",
        "image": "best-art.jpg",
        "medium": "paint on spaceships",
        "price": "$700,000,000",
        "size": "430m x 12m",
        "description": "It's literally a painted spaceship pay me."
      },
      {
        "image": "Also good art",
        "description": "Just a fun painting. Not for sale; I like it in my room"
      }
    ]