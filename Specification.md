* [Chord](#chord)
* [Sankey](#sankey)
* [Parallel Coordinates](#parallel-coordinates)
* [Bi Partite](#bi-partite)
* [Strentched Chord](#strentched-chord)
* [Sequential Sunburst](#sequential-sunburst)

## Chord
```
{
    chart: {
        type: 'chord',
        margin: NoMargin
    },
    color: DefaultCategoricalColor,
    data: {
        source: {
            accessor: null,
            name: null,
            formatter: null
        },
        target: {
            accessor: null,
            name: null,
            formatter: null
        },

        links:[
            {
                accessor: null,
                name: null,
                formatter: null
            },
            {
                accessor: null,
                name: null,
                formatter: null
            }
        ]
    },
    plots: {
        drawTicks: true
    },
    ordering: {
        name: 'row', //row, column or volume
        direction: 'asc'
    }
}
```

# Sankey
```
{
    chart: {
        type: 'sankey',
        margin: NoMargin,
    },
    color: DefaultCategoricalColor,
    plots: {
        horizontal: true, // 'horizontal', 'vertical'
        layout: 32,
        nodeWidth: 15,
        nodePadding: 10,
        colorfulLink: true,
        linkColor: '#000',
        linkOpacity: 0.2,
        nodeOpacity: 1,
        nodeFontSize: 14,
        realTime: false,
        realTimeSpeed: 5000, // 5s
        realTimeInterval: 1 // 1s
    }
}
```

## Parallel Coordinates
```
{
    chart: {
        type: 'parallel_coordinates',
        margin: NoMargin
    },
    color: DefaultCategoricalColor,
    plots: {
        hiddenAxis:[],
        flipAxes: [],
        alpha: 0.25,
        bundlingStrength: 0.5,
        bundleDimension: null,
        composite: 'darken',
        smoothness: 0.0,
        showControlPoints: false,
        animationTime: 1100, // How long it takes to flip the axis when you double click
        brushMode: '1D-axes',
        brushPredicate: 'AND',
        colorDimension: null,
        renderingMode: 'queue',
        dimensions: null,
        autoSortDimensions: 'asc',
        evenScale: null
    }
}
```
## Bi Partite
```
{
    chart: {
        type: 'biPartite',
        margin: NoMargin,
    },
    animation:{
        duration: {
            partite: 500,
        }
    },
    data: {
        source: {
            name: null,
            type: FieldType.STRING,
            accessor: null,
        },

        target: {
            name: null,
            type: FieldType.STRING,
            accessor: null
        },

        links: [
            {
                name: null,
                type: FieldType.NUMBER,
                accessor: null
            },
            {
                name: null,
                type: FieldType.NUMBER,
                accessor: null
            }
        ],
    },
    color: DefaultCategoricalColor,
    plots: {
        buffMargin: 1,
        minHeight: 14,
        gap: 110,
        gapEdge: 140,
        mainRectGap: 10
    }
}
```
## Strentched Chord
```
 {
    chart: {
        type: 'stretched-chord',
    },
    data:{
        source: {
            accessor: null,
            name: null,
            formatter: null
        },
        target: {
            accessor: null,
            name: null,
            formatter: null
        },

        link: {
            accessor: null,
            name: null,
            formatter: null
        }
    },
    color: DefaultCategoricalColor,
    plots: {
        innerRadiusRatio: 0.95,
        opacityDefault: 0.7, //default opacity of chords
        opacityLow: 0.02, //hover opacity of those chords not hovered over
        pullOutSize: 150, //How many pixels should the two halves be pulled apart
        fontSize: '16px',
        emptyPercent: 0.01, //What % of the circle should become empty
        chordPadding: 0.02
    },
}
```

## Sequential Sunburst
```
{
    chart: {
        type: 'sequential-sunburst',
        margin: NoMargin
    },
    color: DefaultCategoricalColor,
    plots: {
        breadcrumb: {w: 75, h: 30, s: 3, t: 10},
        legendMargin: {w: 75, h: 30, s: 3, r: 3}
    }
}
```