# Vident
Vident is a small and lightweight [jQuery](https://jquery.com) component plugin. The name of this library comes from the latin word for "they see". It uses [mustache](https://npmjs.com/package/mustache) for templating. The main philosophy behind this library is that the view layer should not contain any logic. It does have the option of having a "prerender" function in components so that people who do need to do some logic at render can do so.
## Example
```(html)
/* index.html */
<!DOCTYPE html>
<html>
<head>
<title></title>
</head>
<body>
<div id="app">
</div>
<script src="path/to/compiled/script.js">
</script>
</body>
</html>
```

```(javascript)
// main.js
import jQuery from "jquery"
import { setup } from "vident"
import template from "./template.mustache"

const $ = setup(jQuery)

const component = $().createComponent({
  template: template
})

$("#app").renderComponent({
  component: component,
  data: {data: "Hello World!"}
})
```

```(html)
/* template.mustache */
<h1>{{data}}</h1>
```

This will render the component onto the div with an id of app
