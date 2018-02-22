# Start 
> `npm install awesome4-iconpicker`

# Use before 
> 你必須先引入四個主要檔案 <br />
You have to include four file. <br />
* font-awesome-4.7.0.min.css <br />
* awesome4-iconpicker.min.css (from dist folder) <br />
* JQuery <br />
* awesome4-iconpicker.min.js (from dist folder) <br />

`<link rel="stylesheet" href="font-awesome-4.7.0/css/font-awesome.min.css">` <br />
`<link rel="stylesheet" href="dist/awesome4-iconpicker.min.css">` <br />
`<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js"></script>` <br />
`<script src="dist/awesome4-iconpicker.min.js"><script>` <br />

# Use
## base
> Your Html <br />
`<input type='text' class='demo`> <br />
> Your Js <br />
`$('.demo').iconpicker();`
## selected
>  Your Html tag add "data-iconname='iconname'" <br />
`<input type='text' class='demo` data-iconname='book' > <br />
>  Your Js <br />
`$('.demo').iconpicker();`
## outputType
>  Your Html <br />
`<input type='text' class='demo` > <br />
>  Your Js <br />
`$('.demo').iconpicker( {  outputType : 'icon-name'  } );` <br />
`$('.demo').iconpicker( {  outputType : 'html'  } );` <br />
