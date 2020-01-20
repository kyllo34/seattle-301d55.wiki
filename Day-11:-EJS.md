#  EJS (Embedded JavaScript)
- A simple templating language that lets you generate HTML markup with plain JavaScript.
- Install using npm install ejs
- You can pass EJS a template string 
```let ejs = require('ejs'),
    people = ['geddy', 'neil', 'alex'],
    html = ejs.render('<%= people.join(", "); %>', {people: 
    people});```
- You can iterate and use if/else statements 
- You can create variables and insert their values into HTML
