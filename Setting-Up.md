## Setting Up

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
        <script type="text/javascript" src="./js/Validatinator.min.js"></script>
    </body>
</html>
```