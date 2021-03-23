# What I did

1. I ran _makenewplanet_., I used a model from a working instance, it ought to be possible to use one of the themes folders to act as a model.
1. I then changed the config.ini file to config.ini.model (so cron won't run the planet updater)
1. I copied the theme files from $BASEDIR/themes/classic_fancy and its images to the instance i.e. source directory
1. I then edited the config file, it needed a new output dir, new source definitions and new meta facts
1. I made/found the face image files, resized them and placed them in the source images folder.
1. I amended the CSS & HTML files for index.html by adding the feed code, see [planet venus themes](https://davelevy.info/wiki/planet-venus-themes/), on my wiki, I also centred the planet logo. 
1. I copied the images folder and the css file to the output folder
1. I copied the amended model to config.ini
1. I then tested it using ./run_planet.sh ${instancename}