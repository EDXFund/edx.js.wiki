## EDX

> 类

```
var EDX = require('edx');

> EDX.utils
> EDX.version
> EDX.givenProvider
> EDX.providers
> EDX.modules
```

---

### EDX模块
> EDX类的属性
```
EDX.modules
```
将返回具有所有主要子模块的类的对象，以便能够手动实例化它们。
#### 返回
`Object`**: 模块列表:**

* `MC` - `Function`
* `NET` - `Function`

#### 例子
```
EDX.modules
> {
    MC: MC function(provider),
    Net: Net function(provider)
}
```
---

#### EDX对象
> EDX实例

edx.js对象是一个包含所有EDX相关模块的包。
```
var EDX = require('edx');

// "EDX.providers.givenProvider" will be set if in an EDX supported browser.
var edx = new EDX(EDX.givenProvider || 'ws://some.local-or-remote.node:8546');

> edx.eth
> edx.utils
> edx.version
```
---

#### 版本
> EDX版本

```
EDX.version
edx.version
```
包含edx容器对象的版本。

#### 返回
`String`: The current version.

---

#### 工具
> EDX类的属性和EDX实例

```
EDX.utils
edx.utils
```
工具类函数也直接在EDX类对象上公开。


















