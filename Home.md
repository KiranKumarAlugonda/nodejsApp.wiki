Welcome to the nodejsApp wiki!

##nodejs
* v8 javascript runtime
* event driven 
* non blocking standard libraries
* most api's speak **streams**
* extensible via c/c++ add-ons
* provides a package manager module system for js/native extensions


##what nodejs is not
* a framework like django or rails
* a new programming language


##Features of node

run command `node` on terminal , u can use it as command console

##standard librairies
* async by default
* low level
* http is first class citizen


creating a simple basic hello world server

>create a file called app.js

In that write the below code:



var http = require('http'); //http is the node js library


    http.createServer(function(request,response){
    repsonse.writeHead({
        'Content-Type':'text/plain'
    });
    response.end('hello world');
    }).listen(3000);

