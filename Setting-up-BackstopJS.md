If you have chosen to include BackstopJS in your scaffolding you can follow these instructions to help you configure your testing workflow.

Follow the below instructions to set up the BackstopJS tests and update the `backstop.json` file as needed. Be sure you have `PhantomJS` and `CasperJS` installed locally. Open the folder in your command line, and install the needed dependencies:

* `sudo npm install -g phantomjs`
* `sudo npm install -g casperjs`

When the installation is finished continue with the BackstopJS configuration:

* Navigate in your scaffolded project to `/source_folder/bower_components/backstopjs`
* In this folder run the command `npm install` to install all needed files.
* `cd ../../../`

Run this after any change to the backstop.json file to update the references:

### Run with gulp

`gulp update_tests`

Then to run the tests:

`gulp run_tests`

### Run with Grunt

Because BackstopJS is Gulp based this config needs a step more to run smoothly on Grunt. Before every Grunt serve you'll need to run `grunt backstop:setup_tests` once.

`grunt backstop:update_tests`

Then to run the tests:

`grunt backstop:run_tests`

