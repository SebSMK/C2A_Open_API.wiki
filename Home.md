Welcome to the C2A_Open_API wiki!

Remote access to Swagger editor's UI:  
$ sudo swagger project edit -s --host '0.0.0.0'

Remote debug with node-inspector (to be opened in Chrome):  
$ sudo node-inspector --no-preload  
$ sudo nodemon --debug app.js   
or  
$ sudo PORT=10011 NODE_ENV=dev nodemon --debug app.js   
or    
$ sudo PORT=10011 NODE_ENV=dummy nodemon --debug app.js 
