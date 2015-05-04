# `home.json`

artist-base file in brief:

    {
      "artist": "<<your name here>>",
      "tagline": "<<example tagline>> (not necessary ...",
      "description": "This is an example description ..."
    }

## Supported attributes

- "artist" :: type: String (*not mandatory*)
- "tagline :: type: String (*not mandatory*)
- "description" :: type: String (*not mandatory*)

Any non-mandatory options that are omitted in the file will not take up space in the app where they are generally located.

### "artist" attribute

Must be a string value (series of characters wrapped in doublequotes)

This is what will be displayed in big letters on the center of the homepage of the app. In the example `home.json` file with this attribute is `"artist": "<<your name here>>"`

### "tagline" attribute

Must be a string value (series of characters wrapped in doublequotes)

This is what will be displayed in under the "artist" block on the homepage. The text will still be inside the jumbotron box and the text alignment is centered. In the example `home.json` file with this attribute is `"tagline": "<<example tagline>> (not necessary to include if you don't want)"`

### "description" attribute

Must be a string value (series of characters wrapped in doublequotes)

This is what will be displayed in under the jumbotron box on the homepage. The text alignment is centered. In the example `home.json` file with this attribute is `"description": "This is an example description. Describe yourself or whatever in as many or as few words as you want."`