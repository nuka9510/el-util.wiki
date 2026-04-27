# @nuka9510/el-util - Wiki

* nuka9510's javascript element object util for web front-end

---

## Install

```shell
npm i @nuka9510/el-util
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/el-util/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/el-util@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/el-util@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util/dist/esm/index.min.mjs"
    }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util@latest/dist/esm/index.min.mjs"
    }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util@<specific-version>/dist/esm/index.min.mjs"
    }
  }
</script>
```

---

## Usage

* js

```js
elUtil.Common;
```

* mjs

```js
import { Common } from "@nuka9510/el-util";
```

* cjs

```js
const elUtil = require('@nuka9510/el-util');

elUtil.Common;
```

---

## [Interfaces](https://github.com/nuka9510/el-util/wiki/Interfaces)
* **[actionItem](https://github.com/nuka9510/el-util/wiki/Interfaces#actionitem)**
* **[action](https://github.com/nuka9510/el-util/wiki/Interfaces#action)**
* **[allAction](https://github.com/nuka9510/el-util/wiki/Interfaces#allaction)**
* **[interceptor](https://github.com/nuka9510/el-util/wiki/Interfaces#interceptor)**
* **[plugin](https://github.com/nuka9510/el-util/wiki/Interfaces#plugin)**

---

## [Classes](https://github.com/nuka9510/el-util/wiki/Classes)

* **[Common](https://github.com/nuka9510/el-util/wiki/Classes#common)**
  * [Instance properties](https://github.com/nuka9510/el-util/wiki/Classes#instance-properties)
  * [Instance methods](https://github.com/nuka9510/el-util/wiki/Classes#instance-methods)
* **[Interceptor](https://github.com/nuka9510/el-util/wiki/Classes#interceptor)**
  * [Static properties](https://github.com/nuka9510/el-util/wiki/Classes#static-properties)
  * [Static methods](https://github.com/nuka9510/el-util/wiki/Classes#static-methods)
* **[Plugin](https://github.com/nuka9510/el-util/wiki/Classes#plugin)**
  * [Static properties](https://github.com/nuka9510/el-util/wiki/Classes#static-properties-1)
  * [Static methods](https://github.com/nuka9510/el-util/wiki/Classes#static-methods-1)

---

## Example

```
┌── js
│  └── index.mjs
└── view
   └── index.html
```

* `js/index.mjs`

```js
import { Common, Interceptor } from "@nuka9510/el-util";

class Index extends Common {
  get action() {
    return {
      'test-click': [
        { event: 'click', callback: this.onTestClick }
      ]
    };
  }

  constructor() {
    super();

    Interceptor.append({
      action: ['test-click'],
      preHandle: (ev, target, common) => {
        console.debug(ev, target, common);

        alert('preHandle');
      }
    });

    this.init();
  }

  onTestClick(ev, target, common) { console.debug(ev, target, common); }

}

new Index();
```

* `view/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <button type="button" data-eu-action="test-click"> test-click </button>
</body>
<script type="importmap">
  {
    "imports": {
      "@nuka9510/el-util": "https://cdn.jsdelivr.net/npm/@nuka9510/el-util/dist/esm/index.min.mjs"
    }
  }
</script>
<script src="../js/index.mjs" type="module"></script>
</html>
```