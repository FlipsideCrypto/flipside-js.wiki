### JS Fiddle
[View Live FCAS Spectrum Widget Example](https://jsfiddle.net/flipsidejim/f7zpd0uj/28/)

### Quick Example
To render an FCAS Spectrum widget:

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);
  // To render an FCAS widget
  flipside.spectrum("container", {asset: "ZEC"});
</script>
```

## API

_spectrum(id: string, options: object)_
Creates an FCAS Spectrium widget in the given DOM element ID.

### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _options_: Display options for the widget

#### Options _('?' denotes an optional parameter)_
- *assets*: if it's an array of assets then display as a carousel, otherwise render a single asset.
```typescript
assets: string | array
```

- *autoWidth*: set to true to allow the widget to grow to the width of its container.
```typescript
autoWidth?: boolean
```

- *fontFamily*: set global font-family of the widget (defaults to inherit)
```typescript
fontFamily?: string
```

- *icon*: configuration options for the asset's icon
```typescript
icon?: {
  enabled?: boolean;
  style?: object;
}
```

- *mode*: sets default color styles for a dark or light background. These styles can still be overridden by subsequent styling options.
```typescript
mode?: 'light' | 'dark'
```

- *name*: configuration options for the asset's name
```typescript
name?: {
  enabled?: boolean;
  style?: object;
}
```

- *rank*: configuration options for the asset's rank
```typescript
rank?: {
  enabled?: boolean;
  style?: object;
}
```

- *relatedMarkers*: render related/comparative assets on the plot.
```typescript
relatedMarkers?: {
  enabled?: boolean;
  color?: string;
  fontFamily?: string;
  fontSize?: number | string;
  bucketDistance?: number;
};
```

- *spectrumPlot*: configuration options for the asset's spectrum plot
```typescript
spectrumPlot?: {
  enabled?: boolean;
  changeOver?: number;
}
```

- *trend*: configuration options for the asset's trend over "N" days
```typescript
trend?: {
  enabled?: boolean;
  changeOver?: number;
  style?: object;
}
```


#### Default options

```js
flipside.spectrum("container", {
  assets: "BTC",
  mode: "light",
  autoWidth: false,
  fontFamily: 'inherit',
  relatedMarkers: {
    enabled: true,
    assets: ["BTC"],
    color: "#000000",
    bucketDistance: 25
  },
  icon: {
    enabled: true
  },
  name: {
    enabled: true,
    style: {
      "font-size": "20px",
      "font-weight": "400"
    }
  },
  rank: {
    enabled: true
  },
  spectrum: {
    enabled: true,
  },
  trend: {
    enabled: true
  }
});
```