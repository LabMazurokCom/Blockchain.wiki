Add this to page header:
```html
<script src="https://cdn.plot.ly/plotly-latest.min.js"></script>
```

Create <div> element with some id "some_id".

Add
```html
<script>
    var trace = {
        x: response_json.amount_points,
        y: response_json.profit_points,
        mode: 'lines+markers'
    };
    var data = [trace];
    //					var layout = {};
    var layout = {
        title: 'Profit to Amount',
        autosize: false,
        width: 800,
        height: 500,
        xaxis: {
            title: 'Amount, USD'
        },
        yaxis: {
            title: 'Profit, USD'
        }
    };
    Plotly.newPlot('plot', data, layout);
</script>
```