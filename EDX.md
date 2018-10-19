## EDX

> class

```
var EDX = require('edx');

> EDX.utils
> EDX.version
> EDX.givenProvider
> EDX.providers
> EDX.modules
```

---

### EDX.modules
> Property of EDX class
```
EDX.modules
```
Will return an object with the classes of all major sub modules, to be able to instantiate them manually.
#### Returns
`Object`**: A list of modules:**

* `MC` - `Function`
* `NET` - `Function`

#### Example
```
EDX.modules
> {
    MC: MC function(provider),
    Net: Net function(provider)
}
```
---

#### EDX object
> The instance of EDX

The edx.js object is an umbrella package to house all EDX related modules.
```
var EDX = require('edx');

// "EDX.providers.givenProvider" will be set if in an EDX supported browser.
var edx = new EDX(EDX.givenProvider || 'ws://some.local-or-remote.node:8546');

> edx.eth
> edx.utils
> edx.version
```
---

#### version
> Property of EDX class and instance of EDX

```
EDX.version
edx.version
```
Contains the version of the edx container object.

#### Returns
`String`: The current version.

---

#### utils
> Property of EDX class and instance of EDX

```
EDX.utils
edx.utils
```
Utility functions are also exposes on the EDX class object directly.

















