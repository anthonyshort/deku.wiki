## component([proto Object]) => `Component`

Create a new `Component` class. It takes an optional `proto` object that extends the prototype. There are a few special methods you can use to hook into lifecycle events in the component:

* `initialState`
* `propsChanged`
* `beforeMount`
* `afterMount`
* `beforeUpdate`
* `afterUpdate`
* `beforeUnmount`
* `afterUnmount`
* `render`

```js
var {component,dom} = require('deku');

var Button = component({
  render: function(props, state){
    return dom('button', props.text);
  }
});
```

As a shortcut for simple components, you can just pass in a render function:

```js
var Button = component(function(props, state){
  return dom('button', props.text);
});
```

Since the `Component` is just a plain constructor function, you can extend the prototype:

```js
var Button = component();

Button.prototype.render = function(props, state){
  return dom('button', props.text);
};
```

Or even just initialize them for testing:

```js
var button = new Button();
button.on('change', function(state){
  assert(state.text === 'Hello Steve!');
});
button.propsChanged({ name: 'Steve' });
```