### JS Fiddle
[View Live Score Widget Example](https://jsfiddle.net/flipsidejim/x4Lvzuay/)

### Quick Example
To render a Score widget:

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);

  // To render an MultiTable widget
  flipside.score("container", { symbol: "eth" });

</script>
```

## API

_score(id: string, options: object)_
Creates a Score widget in the given DOM element ID.

### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _options_: Display options for the widget

#### Options _('?' denotes an optional parameter)_
- *symbol*: The symbol of the asset to render (i.e. eth, btc)
