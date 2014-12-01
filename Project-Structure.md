File Structure
```
|-- bridge
|-- client       
|   |-- admin                           *same structure as 'pages', but these are related to the admin pages*
|   |-- pages
|   |   |-- *some-page*
|   |   |   |-- *some-page.html*
|   |   |   |-- *some-page.styl*
|   |   |   |-- *some-page.js*
|   |   |-- *some-other-page*
|   |   |   |-- *some-other-page.html*
|   |   |   |-- *some-other-page.styl*
|   |   |   |-- *some-other-page.js*
|-- lib          *utility code*
|   |-- vendor   *third-party utility code*
|-- model        *contains database schemas and validators for queries*
|-- packages     *related code can be put into a single package*
|-- private    
|-- public       *static assets like images*
|-- server       *code which ONLY runs on the server*
|-- settings
|-- tools
```