# Writing you own adapter for Mugshot

`Mugshot` makes an `abstraction layer` between itself and the tools that it makes use of. This is why `Mugshot` can **adapt** to your needs and make your life easier. This abstraction layer is achieved through `interfaces` and `adapters`.

Mugshot exposes an `interfaces` property, where you will find all the existing interfaces for the tools that are used internally:

* [browser](https://github.com/uberVU/mugshot/blob/master/lib/interfaces/browser.js)
* [differ](https://github.com/uberVU/mugshot/blob/master/lib/interfaces/differ.js)
* [fs](https://github.com/uberVU/mugshot/blob/master/lib/interfaces/fs.js) (File System)
* [PNGProcessor](https://github.com/uberVU/mugshot/blob/master/lib/interfaces/png-processor.js)

You can write your own adapter `extending` this `interfaces`, this way you will stay in touch with your **favourites tools**.

## Exemplification

Please also check out the [existing adapters](https://github.com/uberVU/mugshot/tree/master/lib/adapters), after reading this wiki.

```js
var interfaces = require('mugshot').interfaces;
var objectAssign = require('object-assign');

// for an adapter without state
var myAdapter = objectAssign({}, interfaces.Interface, {
  myMethod: function() {
    ...
  }  
});

// for an adapter with state
function MyAdapter(state) {
  this._myState = state;
}

MyAdapter.prototype = objectAssign({}, interfaces.Interface, {
  myMethod: function() {
    ...
  }
});

// then you can simply pass it to Mugshot in the according property
var Mugshot = require('mugshot');

// for browser adapters
new Mugshot(myBrowserAdapter);

// for other adapters, passing it in the options object
new Mugshot(browser, {adapter: myAdapter});
```

Using [object-assign](https://www.npmjs.com/package/object-assign), you don't mutate the objects and you can `override` the `methods` from the `interface`.

The `methods` in the `interface` have as `default implementation to throw Error`, to notify you that you have not override the respectively method.

**If you think that your adapter would be useful for others too, then do a [PR](https://github.com/uberVU/mugshot/pulls).**



