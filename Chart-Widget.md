### JS Fiddle

Line Chart (Single Series)
<br>
[View Line Chart Example (single series)](https://jsfiddle.net/flipsidejim/o69pe0s2/)
<br>
<br>
Line Chart (Multiple Series)
<br>
[View Line Chart Example (multiple series)](https://jsfiddle.net/flipsidejim/529rcqfp/)

### Quick Example
To render a chart widget:

```html
<div id="container"></div>
<script>
  var flipside = new Flipside(YOUR_FLIPSIDE_API_KEY);

  // To render an FCAS Spectrum widget
  flipside.chart("container", {
    title: "Bitcoin Health",
    series: [
      {
        name: "BTC FCAS",
        symbol: "BTC",
        metric: "fcas",
        type: "line",
        yAxis: 1
      }
    ],
    rangeSelector: {
      enabled: true
    }
  });
</script>
```

## API

_chart(id: string, options: object)_
Creates a chart widget in the given DOM element ID.

### Parameters

- _id_: ID of the DOM element in which to create the widget.
- _options_: Display options for the widget

#### Options _('?' denotes an optional parameter)_
- *axisTitles*: an array of titles for each Y axis. The title at position 0 corresponds to the left y-axis, position 1 corresponds to the right y-axis.
```typescript
axisTitles: array<string> // ["FCAS", "Dev"]
```

- *colors*: an array of hex colors for each series (each color in the array maps to its corresponding series by index)
```typescript
colors: array<string> // ["#E44C27", "#7FCCC5"]
```

- *mode*: Light or dark mode.
```typescript
mode: string
```

- *title*: The title of the chart.
```typescript
title: string
```

- *series*: The series to render in the chart.
```typescript
series: array<object> [
  {
     name: string // name of the series
     symbol: string // asset symbol, i.e. 'BTC'
     metric: string // Flipside metric to render ('fcas', 'dev', 'utility', 'market_maturity')
     type: string // type of chart series ('line')
     yAxis: number // 0 to render on the left y-axis, 1 to render on the right y-axis
  },
  ...
]
```

- *rangeSelector*: Configuration options for the date range selector
```typescript
rangeSelector?: {
  enabled?: boolean;
}

#### Default options

```js
flipside.chart("container", {
  title: null,
  series: [],
  axisTitles: null,
  colors: null,
  rangeSelector: {
    enabled: false
  }
});
```