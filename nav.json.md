# `nav.json`

artist-base file in brief:

    {
      "menuItems": [ <<array of unnamed 'pages' objects each supporting "title"
        and "link" necessarily>>
      ],
      "branding": "<<String value (image link or text)>>",
      "brandingIsImage": <<boolean value (true or false)>>
    }

## Supported attributes

- "menuItems" :: type: Array (*mandatory*)
- "branding" :: type: String (*mandatory*)
- "brandingIsImage" :: type: Boolean (*mandatory*)

All options in this file are mandatory. Omission of one or more of these values will have undefined and likely undesirable results.

### "menuItems" attribute

Must be an Array value (series of values separated by commas all contained within brackets ([ and ])).

This is what determines links will be displayed in the navigation bar of the app and where they will direct the user to. 

All objects in this array must have a "title" attribute which is a String. This will be the text that appears in the navigation bar for the link.

All objects in this array must have a "link" attribute which is a String. This is what determines where the user will be directed to when they click the link in the navigation bar of the app. All links should start with a forward slash ("/"). To make a (new) gallery in the app the "link" attribute should have a value of `"/gallery/<<name of gallery>>"` link. This attribute may not have any spaces or any other URL breaking characters.

**Important Note**: When you add a gallery link to your menuItems remember that the last portion of the link text (ie `"/gallery/<<this part>>"`) will be the JSON file the app looks for when populating the gallery with data and images. For example, a link of `"/gallery/my-gallery"` in `nav.json` will explicitly check `my-gallery.json` (and only that JSON) for all of the data to populate that gallery.

It is not recommended to change or remove the Home or About menuItems. 

Example menuItems entry:

    "menuItems": [
      {
        "title": "Home",
        "link": "/"
      },
      {
        "title": "About",
        "link": "/about"
      },
      {
        "title": "My Gallery",
        "link": "/gallery/my-gallery"
      }
    ]

### "branding" attribute

This must be a String value that is either text, or the full name of an image file that is located in `app/assets/images`.

This is what will be displayed on the leftmost portion of the navbar (to the left of the Home link).

It is recommended that if the attribute is text that you keep it short and if the attribute is an image that it is a small image.

### "brandingIsImage" attribute

This must be a boolean value and is what determines whether the app tries to load your branding as text or loads your branding as an image.

If your branding is text this attribute must read as `"brandingIsImage": false`

If your branding is an image this attribute must read as `"brandingIsImage": true`