# `about.json`

artist-base file in brief:

    {
      "content": "<<about you text>>",
      "support": { <<support object containing "title" and "description" optionally>> },
      "events": [ <<array of unnamed 'events' objects each supporting "title",
        "description", "linktext", and "link" optionally>>
      ]
    }

## Supported attributes

- "content" :: type: String (*not mandatory*)
- "support" :: type: Object (*not mandatory*)
- "events" :: type: Array (*not mandatory*)

Any non-mandatory options that are omitted in the file will not take up space in the app where they are generally located, excepting "events". The "Upcoming Events" box will just be empty in that case.

### "content" attribute

Must be a string value (series of characters wrapped in doublequotes)

This is what will be displayed under "About me" on the About page of the app.

### "support" attribute

Must be an object value (series of attribute/value pairs separated by commas all contained within braces ({ and })).

This is what populates the "Support the Artist" section of the About page in the example app. 

The "support" object contains zero, one of, or both attributes "title" and "description". Both attributes if included must have String values. 

### "events" attribute

Must be an Array value (series of values separated by commas all contained within brackets ([ and ])).

This is what will be displayed in the "Upcoming Events" box on the About page. Each Object in the array will be a separate event. Each event object supports optionally "title", "description", "link", and "linktext". "link" and "linktext" should not be used separately. 

Example events value:

    "events": [
      {
        "title": "Live installation",
        "description": "At <<rad venue>> on <<some date>> I'll be painting live! 9pm to 1am it's going to be wild.",
        "linktext": "Check the Event out",
        "link": "http://www.example.com/eventurl"
      }
    ]