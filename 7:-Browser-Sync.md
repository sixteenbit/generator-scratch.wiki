Browser Sync allows you to sync several browsers and devices so that when you change a file, you're able to see it instantly.

To start, open the `Gruntfile.js` located in the root of your theme. Search for: `browserSync` and change the proxy setting to the local development URL for your project.

**Using Browser Sync**

In Terminal run

```
$ grunt watch
```

In a different Terminal window or tab run

```
$ grunt browserSync
```