# Getting Started

### What you'll need

**[Node.js](https://nodejs.org/)**

> My preferred method of installing node is through [Homebrew](http://brew.sh/). This allows you to install with the correct permissions.

```
$ brew cask install npm
```

**[Bower](http://bower.io/)**

```
$ npm install -g bower
```

**[Yeoman](http://yeoman.io/)**

```
$ npm install -g yo
```

### Cloning Scratch

To install generator-scratch clone this repository, enter the directory, and link it to npm:

```
$ git clone git@github.com:mrdink/generator-scratch.git && cd generator-scratch
$ npm link
```

Finally, in the desired project directory, initiate the generator:

```
$ yo scratch
```
