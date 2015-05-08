##So you want to make a new gallery?

Well this is a guide for you. It's reasonably simple and there's really only 3 steps:

1. Get all the pictures for your gallery in the right place

2. Make the gallery JSON file that tells the app about your pictures

3. Add the gallery to your navigation bar

##1. Adding your pictures

In the app directory, navigate to `app/assets/images/galleries/`

If you're starting straight from the cloned app there should already be two directories that exist: `for-sale` and `exhibit`. What you need to do is make a new directory that is named whatever you want to call this gallery.

**Important Note**: *The name of this directory must be URL friendly (which means no spaces or other silly characters)*

Don't worry, if you want the title of your gallery to have spaces or fun characters then you can do that! It'll come up later in step 2. This naming is for internal purposes of the app.

**Recommendation**: You name this directory as an all-lowercase and hyphen-separated version of what you want the gallery title to be. ie. If your gallery will be called "My Awesome Gallery" then you name this directory "my-awesome-gallery".

Next, put all of the pictures you want to display in this gallery in the directory you just created. The names of the files *shouldn't* matter (but I haven't tested them with spaces or other even stranger naming conventions). You'll have to enter the names of these pictures again later, so I recommend that they be short and easy to type. 

##2. Making the Gallery JSON file

Once you're done adding pictures, navigate to the directory `app/assets/json/`. You should see some files already in this directory like `home.json`, `nav.json`, and `about.json`. 

Once there, create a json file that matches the directory name you made for pictures. ie. if you named the directory "my-awesome-gallery" then you now need to create the file `my-awesome-gallery.json`. The names have to match exactly.

Then open the file you just made and populate it with all of the info for your gallery! Details on what data needs to be in this file can be found in [[gallery.json]]

Remember the fun characters you wanted to put in the name of this gallery? You should be able to put those in the value for the "title" attribute of your gallery JSON file. 

Remember to make an object in the "works" array for every picture that you put in the image directory!

##3. Add a navigation link!

Once you've got all that JSON done, you're almost finished! All you have to do now is add a link to your gallery in the [[nav.json]] file. 

Just add a new object to the "menuItems" array that has a title you like and a link that corresponds to the gallery files you just made. Following the previous examples, if you made the `my-awesome-gallery` directory and `my-awesome-gallery.json` file, then in this step the "link" attribute will read as

    "link": "/gallery/my-awesome-gallery"

##Done!