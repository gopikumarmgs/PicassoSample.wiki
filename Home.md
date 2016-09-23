Welcome to the Picasso Sample wiki!

Picasso is an image library for Android. It's created and maintained by Square, and caters to image loading and processing. It simplifies the process of displaying images from external locations. In many cases only a few lines of code is required to implement this neat library.

Picasso shines for displaying remote images. The library handles every stage of the process, from the initial HTTP request to the caching of the image. This can be quite verbose when writing code to perform these actions yourself. In this quick tip, we look at a few common use cases.

How To Configure Picasso

Open build.gradle(Module:app) (module level) and add the following dependencies;

    dependencies {
        compile 'com.squareup.picasso:picasso:2.3.3'
     }

How to Use Picasso

        //Load Image
        Picasso.with(this)
                .load("URL")
                .into(imageView);

        //With Place Holder
        Picasso.with(this)
                .load("URL")
                .placeholder(Place Holder Drawable)
                .into(imageView);

        //With Resize
        Picasso.with(this)
                .load("URL")
                .resize(100,100)
                .into(imageView);

       //With Rotate
        Picasso.with(this)
                .load("URL")
                .rotate(180)
                .into(imageView);

        //with Error
        Picasso.with(this)
                .load("URL")
                .error(R.drawable.error)
                .into(imageView);
