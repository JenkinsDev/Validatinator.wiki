Installing and setting up Validatinator is as easy as any other JavaScript "plugin," but we do offer something that makes this simple process even simpler; you can use [Bower](http://bower.io)!  Here we will show you how to install and set up Validatinator via bower and the original method.

## Bower Method

#### 1 Step Wonder

When installing with bower all it takes is one simple step to grab the most up-to-date version of Validatinator; within your Terminal or command prompt type the following command within your Project's base directory: `bower install validatinator`.  This command will grab all of the Validatinator source files and place them in a directory called `bower_components`.  Now you just link the minified JavaScript file as you would with any other method: see [HERE](https://github.com/JenkinsDev/Validatinator/wiki/Setting-Up#wiki-linking-the-javascript-files).

## Original Method

#### Download The Source

Before doing anything you will need to retrieve the source code by cloning the repository or downloading the zip from [HERE](https://github.com/JenkinsDev/Validatinator/archive/master.zip).  When working with Validatinator on a site that will be pushed to production make sure you download the source from the master branch, this branch will always contain the most stable, up-to-date, code.


#### Running The Source Through Jasmine Testing (Optional)

Now that you have the source at your disposal you can successfully run the Jasmine tests using Grunt, you will need access to PhantomJS to run the tests via the terminal.  Click to learn how to use [Jasmine](http://pivotal.github.io/jasmine/), [Grunt](http://gruntjs.com/) and [PhantomJS](http://phantomjs.org/).

#### Linking The JavaScript Files

Move the Validatinator.min.js file to the directory that houses the rest of your JavaScript source code, once there go ahead and link the Validatinator.min.js file within your HTML source:

```html
<!DOCTYPE html>
<html>
    <head></head>
    <body>
        <!-- Your HTML -->
        <script type="text/javascript" src="path/to/your/js/validatinator.min.js"></script>
    </body>
</html>
```