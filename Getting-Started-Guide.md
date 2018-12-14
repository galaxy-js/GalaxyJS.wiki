# Getting started with GalaxyJS

## Table of contents

  1. [Installing](#installing)
  2. [Creating a GalaxyElement](#creating-galaxy-element)
  3. [Creating a GalaxyDirective](#creating-galaxy-directive)

### <a name="installing">Installing</a>

Actually we don't have an official way to install galaxy (since it is in a very experimental phase).

For now you can use a CDN to import it:

```js
// Using ES-Modules
import * as Galaxy from 'https://cdn.jsdelivr.net/gh/LosMaquios/GalaxyJS/dist/galaxy.esm.js'
```

```html
<!-- Using script tag (which expose Galaxy as a global variable) -->
<script src="https://cdn.jsdelivr.net/gh/LosMaquios/GalaxyJS/dist/galaxy.js"></script>
<script>
  console.log(window.Galaxy)
</script>
```

### <a name="creating-galaxy-element">Creating a GalaxyElement</a>

The main power of Galaxy is based on [Custom Elements](https://developer.mozilla.org/es/docs/Web/Web_Components/Custom_Elements) which uses practically pure (same as browser's API) to create flexible and powerful customizable elements.

This is how you can create a GalaxyElement:

```js
import { setup, html, GalaxyElement } from '<galaxy-cdn>'

class TypicalMessage extends GalaxyElement {

  /**
   * Template of the element
   */
  static get template () {

    /**
     * html`<content>` is just a sintax sugar for 
     * document.createElement('template').innerHTML = '<content>'
     */
    return html`
      <!-- Curly braces delimits expressions {{ <any-js-expression> }} -->
      <p><strong>{{ message }}</strong><p>

      <!-- 
        @<event> allow us to attach events 
        #<method> means the `state` will be injected as first param into the prefixed method
      -->
      <button @click="#invertMessage()"></button>
    `
  }

  constructor () {
    super()
    
    /**
     * `state` is just an object which detect property changes to update the view
     */
    this.state = {
      message: 'Hello World!'
    }
  }

  invertMessage (state) {
    state.message = state.message.split('').reverse().join('')
  }
}

setup({
  // Register main GalaxyElement
  root: TypicalMessage
})
```

Then instance the registered element in your HTML:

```html
<html>
  <head>...</head>
  <body>
    <!--

      By default Galaxy takes the class name (hyphenated) of your element definition as tag name.
      Also you can define a custom tag name by adding the following property to your element definition:

      static get is () {
        return 'custom-name'
      }

    -->
    <typical-message></typical-message>

    <script type="module" src="./elements/tipical-message.js"></script>
  </body>
</html>
```

### <a name="creating-galaxy-directive">Creating a GalaxyDirective</a>

Directives are provided by Galaxy to share functionalities across (non-)custom elements.

You can write your own directive (following the example from the [Creating a GalaxyElement](#creating-galaxy-element) section):

```js
import { GalaxyDirective } from '<galaxy-cdn>'

/**
 * Directives definitions have a similar syntax of elements definitions
 */
class ColoredMessage extends GalaxyDirective {

  /**
   * Hook called every time this directive gets instantiated
   */
  init () {
    this.colorIndex = 0
    this.messageEl = document.createElement('span')
    
    /**
     * `$element` is a reference to a DOM element where the directive has been instantiated
     */
    this.messageEl.append(this.$element.firstChild)
    this.$element.prepend(this.messageEl)
  }

  /**
   * Hook called every time Galaxy detects data changes and performs render
   */
  render () {
 
    /**
     * `$getter` method allows to get the evaluated expression of the directive
     */
    const colors = this.$getter()
    
    this.$element.style.color = colors[this.colorIndex = (this.colorIndex + 1) % colors.length]
  }
}
```

Now we need to instantiate our directive within a `Galaxy scope` and register it.

```js
class TypicalMessage extends GalaxyElement {
  static get template () {

    /**
     * All directive and element instantiation within a `Galaxy root element` has a `Galaxy scope`
     */
    return html`
      <p colored-message="['yellow', 'blue', 'red']"><strong>{{ message }}</strong></p>
      ...
    `
  }
  ...
}

setup({
  root: TypicalMessage,
 
  // Directives registration
  directives: [
    ColoredMessage
  ]
})
```