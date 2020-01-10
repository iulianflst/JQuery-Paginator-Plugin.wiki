
### Quick Guide

To use this script you must include first jQuery, then include flstPagination.js plugin and a css them  located in the css folder:

`<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js" ></script>`
`<script src="flstPagination.js"></script>`

`<rel="stylesheet" href="css/blue-theme.css" type="text/css">`

Create a div with an id:

`<div id="flst-pagination" class="flst-pagination"></div>`

and Create the javascript object:


`  $('#flst-pagination').flstPagination({`
                                    `type:'NORMAL',`
                                    `useFade:true,`
                                    `resultsCount:30,// how many pages do you have ?`
                                    `fnFail:function(){`
                                          `alert('The page can\'t be found');// if the request fails`
                                          `}`
                                    `});`

 

 
## Themes

In the css folder you can choose from the following themes:

`    black-theme.css`
    `blue-theme.css`
    `gray-theme.css`
    `green-theme.css`
    `orchid-theme.css`
    `red-theme.css`

You can create your own theme by extending one of the css file(or start from scratch)

Some css rules are available only on  > IE 9
Properties

When you call the flstPagination method you can pass in the argument  the following properties:

    **params:Object** - send as many variables you need in the post request
    **id:String** - the id of the parent div
    **type:String** - the pagination type. It can be: NORMAL, TWO BUTTONS ore MORE
    **showResultsCount:Boolean** - if is set to true it will always display the first and the last page
    **currentPage:int** - the selected page
    **resultsCount:int** -  how many pages are?
    **useFade:Boolean** - use fade effect ?
    **pageLinksCount:int** - how many page links should be displayed on the page?
    **fnDone:Function**- you can define a custom function when the  request is finished
    **fnFail:Function** - define a custom function that will run anyway
    **fnAlways:Function** - load the first page on startup ?
    **loadFirstPage:Boolean** - load the first page on startup ?
    **sendRequest2:String** - the page where the request will be made

## Translations:

You can pass a lang  properties with the following properties:

    **loading **- the text that will be displayed when the page is loading aside with the loading icon
    **next **- next text
    **prev **- previous text
    **more **- more text

You can edit this lables as you like in what languages you need
