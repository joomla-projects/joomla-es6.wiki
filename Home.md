# How to transform a Joomla script to es6

1) Run `npm install`
2) Copy `my-lib.js` to `my-lib.es6.js`
3) Fix code style errors according to our code styles `npm run lint:js`
4) Further adjustments and fixed
5) Run `node build/build-modules-js/compile-es6.js` to compile the es6 script.  