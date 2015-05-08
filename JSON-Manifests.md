##### The artist-base app uses many JSON files to allow you to easily personalize and change the content of the app when you clone it for your own purposes. The following information and pages should assist you in determining how to manage these files to best suit your needs.

## Organization

All JSON Manifests are located in the `app/assets/json/` directory of the project.

There are 3 mandatory JSON Manifests that *must* be in this directory for the app to function properly:
- `home.json`
- `about.json`
- `nav.json`

Additionally, there may be (theoretically) any number of JSON Manifest files named as `<gallery name>.json` where `<gallery name>` is something relevant to you that will control the content of your gallery pages. Two examples of this are `for-sale.json` and `exhibit.json` (which you can modify and use or which you may delete and then create your own).

## File names

It is recommended that all JSON files in the `app/assets/json/` directory be named in all lowercase with hyphen separated words. This is not strictly necessary but file names containing spaces (and other more creative and silly naming conventions) have not been tested for compatibility with the app *whatsoever*. 

## Links to individual file details

- [[home.json]]
- [[about.json]]
- [[nav.json]]
- [[gallery.json]]