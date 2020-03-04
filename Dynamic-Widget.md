### JS Fiddle Demo

[Dyanmic Widget demo configured to display the FCAS Spectrum Visual](https://jsfiddle.net/flipsidejim/5a3v6brz/9/)

### Quick Example
To render a Dynamic widget: <br>
_**Note**: the widgetId below is unique to each widget and will be provided to you for each widget by Flipside._

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);
  // To render an FCAS Spectrum widget
  flipside.dynamic("container", {
     widgetId: "<widget_id>",
     asset: {
       symbol: "BTC"
     }
  });
</script>
```

## API

_dynamic(id: string, options: object)_
Creates a Dynamic widget in the given DOM element ID.

### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _options_: Render options for the widget

#### Options _('?' denotes an optional parameter)_
- *widgetId*: The widget ID, unique to the widget being rendered on a page. This is provided by Flipside Crypto.
```typescript
widgetId: string
```

- *asset*: The single asset to render. Either an asset ID or symbol may be provided.
```typescript
asset: object {
  id?: integer // asset id to symbol mappings can retrieved here: https://api-docs.flipsidecrypto.com/#operation/getAssets
  symbol?: string // symbol of the asset
}
```