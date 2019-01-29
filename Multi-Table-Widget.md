### JS Fiddle
*"Detailed" Multi Table Widget Example (all columns):*
<br>
[View Live 'Detailed' Multi Table Widget Example](https://jsfiddle.net/flipsidejim/hafj7drm/)

*"Thin" Multi Table Widget Example (fewer columns):*
<br>
[View Live 'Thin' Multi Table Widget Example](https://jsfiddle.net/flipsidejim/09esjko3/)

### Quick Example
To render a Multi Table widget:

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);
  // To render an MultiTable widget
  flipside.multiTable("container", {
    columns: ["trend", "userActivity", "developerBehavior", "marketMaturity", "rank"],
    exlusions:["gas"],
    fontFamily: 'inherit',
    limit: 10,
    mode: "light",
    rows: {
      alternating: true,
      alternatingColors: "#eeeeee",
      dividers: false
    },
    title: {
      text: "Top Coins"
    },
    trend: {
      enabled: true,
      changeOver: 7
    }
  });
</script>
```

## API

_multiTable(id: string, options: object)_
Creates a Multi Table widget in the given DOM element ID.

### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _options_: Display options for the widget

#### Options _('?' denotes an optional parameter)_
- *assets*: A set of coins to display. This can be an array of symbols or a string of a pre-defined collection.
```typescript
assets?: string | array<string> // i.e. "btc" or ["btc", "eth", "zec",...]
```

- *autoWidth*: Set to true to allow the widget to grow to the width of its container.
```typescript
autoWidth?: boolean
```

- *columns*: Set the columns to display and their order. Valid columns: ["trend", "userActivity", "developerBehavior", "marketMaturity", "rank"]
```typescript
columns?: array<string> // i.e. ["trend", "userActivity", "developerBehavior", "marketMaturity", "rank"]
```

- *exclusions*: Collection of asset symbols to explicitly exclude from the table.
```typescript
exclusions?: array<string> // i.e. ["trx", "gas"]
```

- *fontFamily*: Set global font-family of the widget (defaults to inherit)
```typescript
fontFamily?: string
```

- *headers*: Configuration options for the table headers
```typescript
headers?: {
  color?: string;
  style?: object;
}
```

- *limit*: Limit the number of assets to display.
```typescript
limit?: number
```

- *mode*: Sets default color styles for a dark or light background. These styles can still be overridden by subsequent styling options.
```typescript
mode?: 'light' | 'dark'
```

- *rows*: Configuration options for the table rows
```typescript
rows?: {
  alternating?: boolean;
  alternatingColors?: string[];
  dividers?: boolean;
  dividersColor?: string;
  style?: object;
}
```

- *title*: Text and style of the title.
```typescript
title?: {
  text: string;
  style?: object;
}
```

- *trend*: Configuration options for the asset's trend over "N" days
```typescript
trend?: {
  enabled?: boolean;
  changeOver?: number;
  style?: object;
}
```


#### Default options

```js
flipside.multiTable("container", {
  autoWidth: false,
  assets: "btc",
  columns: ["trend", "userActivity", "developerBehavior", "marketMaturity", "rank"],
  exlusions: null,
  fontFamily: 'inherit',
  headers: null,
  limit: 10,
  mode: "light",
  rows: {
    alternating: true,
    alternatingColors: "#eeeeee",
    dividers: false,
    dividersColor: "#979797",
    style: {}
  },
  title: {
    text: null,
    style: {}
  },
  trend: {
    enabled: true,
    changeOver: 7,
    style: {}
  }
  
});
```