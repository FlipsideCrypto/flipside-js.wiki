### JS Fiddle

Single Asset Spectrum Widget
<br>
[View Live FCAS Spectrum Widget Example](https://jsfiddle.net/flipsidejim/edk823fb/)
<br>
<br>
Multi-Asset Carousel Spectrum Widget
<br>
[View Live FCAS Spectrum Widget Carousel Example](https://jsfiddle.net/flipsidejim/h4qn61om/)

### Quick Example
To render an FCAS Spectrum widget:

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);
  // To render an FCAS Spectrum widget
  flipside.spectrum("container", {
   asset: {
     id: 1, 
     highlights: ["ZEC", "LTC", "ETH"]
   }
  });
</script>
```

## API

_spectrum(id: string, options: object)_
Creates an FCAS Spectrum widget in the given DOM element ID.

### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _options_: Display options for the widget

#### Options _('?' denotes an optional parameter)_
- *asset*: The single asset to render.
```typescript
asset: object {
  id: integer // asset id to symbol mapings can retrieved here: https://api-docs.flipsidecrypto.com/#operation/getAssets
  highlights?: array<string> // comparative assets to highlight i.e ['eth', 'zec', ...]
} 
```

- *assets*: The assets to render as a carousel.
```typescript
assets: array<object> [
  {
     id: integer // // asset id to symbol mapings can retrieved here: https://api-docs.flipsidecrypto.com/#operation/getAssets
     highlights?: array<string> // comparative assets to highlight, i.e. ["btc", "zec",...]
  },
  ...
]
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
}
```

- *relatedMarkers*: Render related/comparative assets on the plot.
```typescript
relatedMarkers?: {
  enabled?: boolean;
  color?: string;
  fontSize?: number | string;
  bucketDistance?: number;
};
```

- *spectrumPlot*: Configuration options for the asset's spectrum plot
```typescript
spectrumPlot?: {
  enabled?: boolean;
}
```

- *trend*: Configuration options for the asset's trend over "N" days
```typescript
trend?: {
  enabled?: boolean;
  changeOver?: number;
}
```


#### Default options

```js
flipside.spectrum("container", {
  asset: {
    id: 1,
    highlights: ["ZEC", "LTC", "ETH"]
  },
  autoWidth: false,
  fontFamily: 'inherit',
  icon: {
    enabled: true
  },
  mode: "light",
  name: {
    enabled: true,
    style: {
      fontSize: "20px",
      fontWeight: 400
    }
  },
  rank: {
    enabled: true
  },
  relatedMarkers: {
    enabled: true,
    color: "#000000",
    bucketDistance: 35,
    lineDistance: 25
  },
  spectrumPlot: {
    enabled: true,
  },
  trend: {
    enabled: true
  }
});
```