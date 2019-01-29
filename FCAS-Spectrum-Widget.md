### JS Fiddle
[View Live FCAS Spectrum Widget Example](https://jsfiddle.net/flipsidejim/f7zpd0uj/28/)

### Quick Example
To render an FCAS Spectrum widget:

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);
  // To render an FCAS Spectrum widget
  flipside.spectrum("container", {assets: "ZEC"});
</script>
```

## API

_spectrum(id: string, options: object)_
Creates an FCAS Spectrum widget in the given DOM element ID.

### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _options_: Display options for the widget

#### Options _('?' denotes an optional parameter)_
- *assets*: The asset(s) to render. If it's an array of assets then display as a carousel, otherwise, render a single asset.
```typescript
assets: string | array
```

- *autoWidth*: Set to true to allow the widget to grow to the width of its container.
```typescript
autoWidth?: boolean
```

- *fontFamily*: Set global font-family of the widget (defaults to inherit)
```typescript
fontFamily?: string
```

- *icon*: Configuration options for the asset's icon
```typescript
icon?: {
  enabled?: boolean;
  style?: object;
}
```

- *mode*: Sets default color styles for a dark or light background. These styles can still be overridden by subsequent styling options.
```typescript
mode?: 'light' | 'dark'
```

- *name*: Configuration options for the asset's name
```typescript
name?: {
  enabled?: boolean;
  style?: object;
}
```

- *rank*: Configuration options for the asset's rank
```typescript
rank?: {
  enabled?: boolean;
  style?: object;
}
```

- *relatedMarkers*: Render related/comparative assets on the plot.
```typescript
relatedMarkers?: {
  enabled?: boolean;
  color?: string;
  fontFamily?: string;
  fontSize?: number | string;
  bucketDistance?: number;
};
```

- *spectrumPlot*: Configuration options for the asset's spectrum plot
```typescript
spectrumPlot?: {
  enabled?: boolean;
  changeOver?: number;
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
flipside.spectrum("container", {
  assets: "BTC",
  autoWidth: false,
  fontFamily: 'inherit',
  icon: {
    enabled: true,
    style: {} 
  },
  mode: "light",
  name: {
    enabled: true,
    style: {}
  },
  rank: {
    enabled: true,
    style: {}
  },
  relatedMarkers: {
    enabled: true,
    assets: ["zec", "xrp"],
    color: "#000000",
    bucketDistance: 25
  },
  spectrumPlot: {
    enabled: true,
  },
  trend: {
    enabled: true,
    style: {}
  }
});
```