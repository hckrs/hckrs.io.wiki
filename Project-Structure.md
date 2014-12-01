```
root
|- bridge             # API between client and browser for Meteor.call()
|- client             # code which ONLY runs on the client
|  |- admin           # same structure as 'pages', but then for admin
|  |- lib             # utility code (client)
|  |  |- vendor       # third-party utility code (client)
|  |- pages           # contains pages for every route, e.g. /hackers, /about
|  |  |- page1        # pages contain HTML, CSS (stylus) and JavaScript. 
|  |  |  |- page1.html
|  |  |  |- page1.styl
|  |  |  |- page1.js
|  |  |- page2
|  |  |  |- page2.html
|  |  |  |- page2.styl
|  |  |  |- page2.js
|- lib                # utility code (client+server)
|  |- vendor          # third-party utility code (client+server)
|- model              # contains database schemas and validators for queries
|- packages           # related code can be put into a single package
|- private            # static assets, accessed ONLY by the server
|- public             # static assets, e.g. PUBLIC images like /img/logo.png
|- server             # code which ONLY runs on the server
|- settings           # 'hckrs' executable attaching this files on start up
|- tools              # command line scripts used by the 'hckrs' executable
```