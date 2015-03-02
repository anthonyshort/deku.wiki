Deku uses [virtualize](https://github.com/anthonyshort/virtualize) to render virtual DOM trees. This is a separate module that is not included directly in Deku.

---

#### dom(type String, attributes Object, children Array)

The `dom` function is what is used to create virtual nodes. You'll use this instead of traditional templates. There are a number of signatures for this method to make creating nodes easy. You can leave out the `attributes` or the `children` parameter.

If there is only one child node, you can use that instead of an array: `dom('div', { id: 'test' }, 'This is the content')`
