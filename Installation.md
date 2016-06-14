# Prerequisites

Make sure Node and npm are installed. A great guide can be found here: https://docs.npmjs.com/getting-started/installing-node

Install Yeoman, Bower npm install -g yo bower (one-time global install) or update: npm update -g yo bower.
Install this generator with npm install -g generator-patternlab-starterkit (one-time global install) or update: npm update -g generator-patternlab-starterkit.
Note: Mac users need to run above commands with sudo.

# Installation

Please make sure your system meets the prerequisites

* Run `npm update -g generator-patternlab-starterkit`
* From the terminal, navigate to your site's directory.
* Type `yo patternlab-starterkit`, answer a few questions about your project, and wait.
* Bask in the glory of your fully scaffolded patternlab installation.

# Setting up the Automatic CSS Regression Testing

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

`grunt backstop:update_tests`

Then to run the tests:

`grunt backstop:run_tests`

