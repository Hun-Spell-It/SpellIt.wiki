# **Introduction**

This Wiki article will walk developers through everything they need to install/setup to get a local copy of SpellIt. For everything GitHub related, please see [SpellIt's Github Strategy](https://github.com/Hun-Spell-It/SpellIt/wiki/SpellIt's-GitHub-Strategy). Once you have a local copy of the repo, it's time to install the necessary dependencies.

If you are just looking for the most basic setup to get up and running, you only need to follow the **Angular Setup** section. However, if you wish to work at all with the database/affix generation, take a look at the **Python Setup** and **Haskell Setup** guides as well.

***

# **Angular Setup**
<details>
<summary> Expand </summary>


***

This section of this wiki is the only absolutely necessary piece to get a local copy that works up and running. The angular code by default connects to the main server and allows all of the code to run correctly. To make changes to the heart of the code (The Python and Haskell code), the additional setup sections are necessary. 

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 6.2.2.

## Install NPM
You need the node package manager (NPM) 
To check whether you have it in your terminal, command line, type: `npm -v`
If it shows a version of npm, you're good. 
Otherwise, just go to https://nodejs.org/en/download/ and install NPM.

## Install Angular Project's Dependencies
The following command will look at package.json file under the project directory and install all stuff under "dependencies" and "devDependencies" which includes Angular CLI (commands starts with 'ng')
```
> npm install
```

## Run the project
To serve the project to the browser, run:
```
> ng serve -o
```
The -o flag tells the CLI to launch your browser with the project. 
Now, you're able to watch your Angular 6 project as you code and it will ***automatically reload*** the page on browser for you.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `--prod` flag for a production build.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI README](https://github.com/angular/angular-cli/blob/master/README.md).

***

</details>

# **Python Setup**
<details>
<summary> Expand </summary>


***
## Stuff Here


***

</details>

# **Haskell Setup**
<details>
<summary> Expand </summary>


***
## Installing Haskell
We could write out a guide about how to do this, but fortunately, someone already did! Check it out here and follow instructions to get version 8.2.2 or newer: [Haskell's Website](https://www.haskell.org/downloads)

## Installing Dependencies
All libraries that are imported in **WebtoHunspell.hs** must be installed locally.
You can use the following command to install the requisite libraries:
     
```
$ cabal install --only-dependencies
```

***

</details>