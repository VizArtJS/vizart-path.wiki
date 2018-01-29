[<img alt="Bi Partite" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/partite.jpg">](https://vizartjs.github.io/partite.html)

* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { BiPartite } from 'vizart-path';
import 'vizart-path/dist/vizart-path.css';

const options = {
	data: {
		source: {
			name: 'product',
			type: 'string',
			accessor: 'product'
		},

		target: {
			name: 'customer',
			type: 'string',
			accessor: 'customer'
		},

		links: [
			{
				name: 'volume',
				type: 'number',
				accessor: 'volume'
			},
			{
				name: 'profit',
				type: 'number',
				accessor: 'profit'
			}
		],
	},
};

const _data = ...
const _chart = new BiPartite('#chart', options);
_chart.render(_data);
```
# API
Default options:
```javascript
{
    chart: {
        type: 'biPartite',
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
    }
}
```
## plots.buffMargin
margin. 1 by default
## plots.minHeight
minimum height of rects. 14 by default
## plots.gap
determines gap between rects. 110 by default
