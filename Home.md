Welcome to the ProyectoHaskell-I-2014 wiki!

this is an example 

`function dataURItoBlob(dataURI,fileName) {`

    `var binary = atob(dataURI.split(',')[1]);`
    `var array = [];`

    `for(var i = 0; i < binary.length; i++) {`
        `array.push(binary.charCodeAt(i));`
    `}`
    `return new File([new Uint8Array(array)], fileName);`
`}`