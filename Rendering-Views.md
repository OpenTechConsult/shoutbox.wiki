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

In this project, we'll only use `res.render()`. If we look at `./routes/index.js` a function is defined that invokes `res.render('index')` in order to render the `./views/index.ejs`.

