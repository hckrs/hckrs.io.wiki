File Structure
```
|-- bridge                             # API between client and browser for Meteor.call() commands
|-- client                             # code which ONLY runs on the client
|   |-- admin                          # same structure as 'pages', but related to the admin pages
|   |-- lib                            # utility code (client)
|   |   |-- vendor                     # third-party utility code (client)
|   |-- pages                          # contains pages for every route, e.g. /hackers, /about, /home
|   |   |-- some-page*                 # every page can contain HTML, CSS (stylus) and JavaScript. 
|   |   |   |-- some-page.html
|   |   |   |-- some-page.styl
|   |   |   |-- some-page.js
|   |   |-- some-other-page
|   |   |   |-- some-other-page.html
|   |   |   |-- some-other-page.styl
|   |   |   |-- some-other-page.js
|-- lib                                # utility code (client+server)
|   |-- vendor                         # third-party utility code (client+server)
|-- model                              # contains database schemas and validators for queries
|-- packages                           # related code can be put into a single package
|-- private                            # static assets that can be accessed ONLY by the server
|-- public                             # static assets that are PUBLIC available like images, e.g. /img/favicon.png
|-- server                             # code which ONLY runs on the server
|-- settings                           # 'hckrs' executable automatically attach settings file on start up
|-- tools                              # command line scripts used by the 'hckrs' executable
```