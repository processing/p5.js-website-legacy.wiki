Examples help demonstrate different programming concepts and functionality of the library. They can be found on the [p5.js examples page](http://p5js.org/examples), and run on the page, allowing people to edit and play with them. We are in the process of porting [examples](http://processing.org/examples/) from the Processing site, as well as creating new ones, and would love your help. 

Below are the steps below to add your own. If you do not want to attempt command line building of your examples, you can stop after the first two sections, and send an email to [hello@p5js.org](mailto:hello@p5js.org) with your examples attached, clearly indicating their title/topic. Otherwise, follow through to the end and submit a pull request!

## Getting started

0. If you are not yet familiar with GitHub we recommend checking out [this tutorial](https://guides.github.com/activities/hello-world/).
1. Install [node.js](http://nodejs.org/), which also automatically installs the [npm](https://www.npmjs.org) package manager.
2. [Fork](https://help.github.com/articles/fork-a-repo) the [p5.js-website repository](https://github.com/processing/p5.js-website) into your own GitHub account.
3. [Clone](https://help.github.com/articles/cloning-a-repository/) your new fork of the repository from GitHub onto your local computer. 
4. Using the command line, navigate to the `src/data/examples/build_examples` folder, and install all its necessary dependencies with npm.
  ```
  cd src/data/examples/build_examples
  npm install
  ```


## Make an issue

1. Create a new issue on the [p5js.org github repository](https://github.com/processing/p5.js-website) listing the examples you are creating with your name, so efforts aren't duplicated.


## Create your example

1. First, build and test the example code using your own HTML file, linking to the most recent version of p5.js. You can find examples to port [here](http://processing.org/examples/).
  * Please use two spaces tabs and see this [style guide](https://github.com/rwaldron/idiomatic.js/) for more specifics about styling your code. Examples should typically be 710px wide, and a recommended height is 400px. Feel free to modify these dimensions, especially the height as appropriate.

2. At the top of the JS file you create, add a heading using the template below. You can also copy and paste from another example file [here](https://github.com/processing/p5.js-website/tree/master/src/data/examples/en/00_Structure).
  * The frame displaying your running example will default to the size you set with createCanvas() but if you'd like to specify an alternate size (maybe because you have elements outside the canvas, for example), add the @frame line.
```javascript
/*
 * @name Your Example Name Here (This shows up on the examples page as well.)
 * @frame 710,400 (optional)
 * @description Write a description of your example here. This gets displayed
 * on the page underneath your example. You can use <br><br> to add a line
 * break. Please limit lines to 80 columns (total characters) long.
 */
```

## Add your example to p5js.org

1. When your example is created, place your single JS file with your code and heading (do not include the HTML or p5.js) in the [src/data/examples/en/](https://github.com/processing/p5.js-website/tree/master/src/data/examples/en/) folder of the [p5js.org repository](https://github.com/processing/p5.js-website). 
  * Note that the subfolder determines the topic heading it displays under on the index. Add your file into the appropriate folder, or create a new one if necessary. The XX_ prefix determines the order the topics display in on the index page. If you do need to create a new folder, you will also need to add the folder name to the `examples` section near the end of both the [src/data/en.yml](https://github.com/processing/p5.js-website/tree/master/src/data/en.yml) and [src/data/es.yml](https://github.com/processing/p5.js-website/tree/master/src/data/es.yml) files in order for the headings to show up properly on the main Examples page of the website.
  * Your file can be named anything, but include an XX_ prefix before the name. This number (starting with 00) indicates the order that the files will show up on the page. The name of the link on the examples page is taken from the @name field in the JS file.

2. Place duplicate copies of the file in the corresponding folders in (src/data/examples/es/)[https://github.com/processing/p5.js-website/tree/master/src/data/examples/es/]. This allows us to build a spanish version of the example. Add a comment [here](https://github.com/processing/p5.js-website/issues/8) mentioning the example you've added, so we may translate the title and description text.

3. If you have any extra files that need to be included (images, JSON, etc), place them in the [src/data/examples/assets](https://github.com/processing/p5.js-website/tree/master/src/data/examples/assets) folder. Try to keep these files small.

4. Then,  To build everything, type:
  ```
  grunt server
  ```

5. A local build of the p5js.org site should open in your web browser and you can navigate to the examples page to see your changes.

6. Submit a pull request!


## Notes about translating examples
* All examples pages are built from `src/data/examples`.
* Within the examples folder, there is a folder for each of the three languages we currently support: `en/`, `es/`, and `zh-Hans/`. When adding a new example, first add an English version of the file to the `en/` folder, then make sure it is duplicated in the same place in all other languages, then translate for whichever languages you can. If you have created a new folder, add entries to the YAML files with the foldername as the key.
* The folder, file, and numbering structure should match exactly between the different languages. Do not change the filenames. The text for the example name, description, and source code are all in the .js files in the folders.
* Assets for the examples are placed in `src/data/examples/assets`.
* Translations for the topic headers on the example index page are done in the YAML files (`src/data/*.yml`).

## Questions?
Email [hello@p5js.org](mailto:hello@p5js.org) for help!


