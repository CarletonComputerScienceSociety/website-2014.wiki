Creating a simple new page is easy and making a more advanced page is also simple if you know a little about [routes in Express](http://expressjs.com/3x/api.html#app.get). 

## Terminology: Model, View/Template, Route

### Route

The *route* is the URL which is accessed to visit your page (example, `www.mysite.com/about`, `/about` is the route). The browser performs a `GET` request which must be handled. This is handled through a callback function which takes in a request and responds accordingly. Usually this means responding with instruction to render a *view* given a certain *model*.

### Model

The model is a chunk of data which is passed to the view. This is useful, as the server can prepare data which must be rendered before the page begins to load. The CCSS convention is to pass a model containing `title` and `body`, where `body` contains all of the data you wish to send. 

### View

The view is the thing that is seen by the end user. We use [Jade](http://jade-lang.com/) as a template engine for our views. This allows us to pass a model to some Jade code which is then compiled into HTML using the data we passed. 

## Create the Route

Normally you would add a `GET` handler in `app.js`, however we have simplified the process. 

Open the file `routes/index.js`. This contains all of the route **callback** functions; the functions called when the client visits your route in a browser.In this file there is an array-like object called "pages". All standard pages will be put into there (by standard I mean no special URL tricks like having podcasts/1, podcasts/2. Only ones directly accessible by the page name at /foo). The array is filled with the needed callback functions. Index is not included in this array. 

If we want to make a new page /foo, where the jade file is bar.jade, the code would look like the following:
```javascript
pages['foo'] = function(req, res) {
  res.render('bar', {title: 'Foo Page', body: {}});
};
```

## Creating the View

To make the view, you will need to create a new file, usually named the same as the route. This file will be in `/views` and be a `.jade` file. 

Every view starts with these two lines:
```javascript 
extends layout

block content
```

And the remainder of your code must be indented after that. This simply ensures that the header and footer are included and that the HTML you provide is placed into the proper location. From there on, simply use Jade. There are many resources available for this and it's pretty simple once you get the hang of it. 

There is one additional helper available. If you need to load scripts specifically for a page, you may use the `block head` helper. Anything indented after the `block head` helper is code which is added in between the page's `<head></head>` tags. The title is added automatically in `views/layout.jade` using the title passed in `routes/index.js`.