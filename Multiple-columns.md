When trying to divide a page into multiple columns, you can use this simple snippet of grid CSS:

```css
* {
	-moz-box-sizing: border-box;
	-webkit-box-sizing: border-box;
	box-sizing: border-box;
}

.grid {
	margin: 0 0 20px 0;
}
.grid:after {
	content: "";
	display: table;
	clear: both;
}
[class*='col-'] {
	float: left;
	padding-right: 20px;
}
.grid [class*='col-']:last-of-type {
	padding-right: 0;
}
.col-2-3 {
	width: 66.66%;
}
.col-1-3 {
	width: 33.33%;
}
.col-1-2 {
	width: 50%;
}
.col-1-4 {
	width: 25%;
}
.col-3-4 {
	width: 75%;
}
.col-1-8 {
	width: 12.5%;
}
```

__Note:__ This does set `box-sizing: border-box` on __all__ elements. To avoid this change `* {` to 
`[class*='col-']`.

__Todo:__ Try http://www.meetsally.com/.