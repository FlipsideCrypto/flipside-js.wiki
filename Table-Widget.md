### JS Fiddle
[View Live Table Widget Example](https://jsfiddle.net/flipsidejim/vsh5dq9y/7/)

### Quick Example
To render a Table Widget:

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);
  // To render a Table widget
  flipside.createTable("container", "ZEC", {
    dark: true
  });
</script>
```

### API
_creatTable(id: string, symbol: string, options: object)_
Creates a Table widget in the given DOM element ID. Widget background is transparent in order to inherit the page background color.

#### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _symbol_: Symbol of the asset. e.g "BTC"
- _opts_: Display options for the widget

#### Options

- `dark: boolean`: Renders the widget with white text.
- `borderColor: string`: Hexcode of the border table border color. Defaults to "#737e8d".

#### Default options

```js
flipside.createTable("container", "ZEC", {
  dark: true,
  borderColor: "#737e8d"
});
```
