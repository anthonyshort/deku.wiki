## Scene

When rendering a Component to the DOM, a scene object is returned that handles rendering the tree of components on each frame using `requestAnimationFrame`.

```js
var scene = Button.render(document.body);
```

#### scene.setProps(props Object, [callback Function]) => `Promise`

```js
scene.setProps({ todos: data }, function(){
  console.log('Scene updated!');
});
```

Set the `props` on the top-most component in the tree. This will invalidate the scene and the entire tree of components will be re-rendered on the next frame. Pass in a function that will be called after the scene has been updated.

It also returns a Promise if the environment supports them, so you can use that instead of the callback.

```js
var promise = scene.setProps({ todos: data });
```

#### scene.pause()

```js
scene.pause();
```

Stop re-rendering of the scene. No changes to components will trigger a render.

#### scene.resume()

```js
scene.resume();
```

Resume rendering of the scene on each frame.

#### scene.remove()

Remove the scene and all components from the DOM. This will call the unmount hook on every component in the tree.

#### scene.update()

Update the components in the scene if the scene is currently dirty.

#### scene.channel()

Update the components in the scene if the scene is currently dirty.