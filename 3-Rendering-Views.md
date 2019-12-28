# Rendering Views

In this project application we will use **EJS templates**. But we need to keep in mind that almost any template engine in **NODE** community can be used. **EJS** is similar to other templating language found in other web development platforms (_PHP_, _JSP_, _ERB_). 

Rendering views is very important in nearly every application. Rendering views can concern an entire web page, a fragment of HTML or even an RSS feed. The concept of rendering view is simple. We pass data to a view and that data is transformed to HTML for web applications.

The figure below illustrate how a view creates a new representation of data.

![HTML template plus data = HTML view of data](https://dpzbhybb2pdcj.cloudfront.net/cantelon2/Figures/06fig08.jpg)

The template that generate the figure above can be found in the following snippet.

```html
<h1><%= name %></h1>
<p><%= name %> is a 2 years old <%= species %>.</p>
```

Express provides two ways to render views:

* At the **application level** with `app.render()`
* At the **response level** with `res.render()` which uses `app.render()` internally.

In this project, we'll only use `res.render()`. If we look at `./routes/index.js` a function is defined that invokes `res.render('index')` in order to render the `./views/index.ejs` as shown in the following code.

```js
router.get('/', function(req, res, next) {
  res.render('index', { title: 'Express' });
});
```

Before we look at `res.render()` closely, let's see how to configure the view system.

## Configuring the view System

Configuring Express view system is very simple. Even though the **`express`** command generated the configuration for us, it's still useful to know what is behind the scenes, so we can make change when needed to.
Configuring the view system generally  consist of three things :

* Adjusting the view lookup
* Configuring the template engine
* Enable view caching to reduce file I/O

### Changing the lookup directory

Here is the snippet of the **views** setting created by Express.

>  `app.set('views', __dirname + '/views');`

This snippet specifies the directory that express will use during view lookup. 
It's a good idea to use **`__dirname`** so that the application is not dependent on the current working directory.

