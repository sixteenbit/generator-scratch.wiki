# Scratch

## About

Scratch is a starter theme generator based on <code>_s</code> and <code>Foundation</code>. It's a theme meant for hacking so don't use it as a <em>Parent Theme</em>. Instead try turning it into the next, most awesome, WordPress theme out there.

## Setup

#### Install Yeoman

    npm install -g yo
    
#### Install Grunt.js

    npm install -g grunt-cli

#### Install Bower

    npm install -g bower

#### Install generator-scratch

    npm install -g generator-scratch

Lot's of code will happen. This may take a few minutes. Go make a beverage! When it's done you can use the generator like so... Navigate to your development WordPress theme folder [change path as needed]:

    cd ~/Sites/Development/Wordpress/wp-content/themes

Run the generator

    yo scratch

You will be prompted with a few basic questions to help the setup get started. Once you get past the description question you will again see lots of code. That's grunt and bower doing their thing. It's also time to drink your beverage!

Navigate to your new theme:

    cd newtheme
    
In the root of your theme, run the following:

`npm i && bower i`

Then run `grunt` to build the project.