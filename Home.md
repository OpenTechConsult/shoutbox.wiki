# EXPRESS

[**Express**](http://expressjs.com/) is a popular web framework formerly built on [**Connect**](https://www.npmjs.com/package/connect). It is still compatible with Connect middleware. Express comes with basic functionalities such as : serving static files, URL routing, application configuration. 

In this project, we will implement a new Express app by using Express skeleton app generator. By the end of this hands-on project, we will be able to build our own Express web apps and RESTFul APIs

## Generating the application skeleton

Express does not impose application structure on developers. A minimal Express application can be as small as the following listing.

```js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hello');
});
app.listen(3000);
````

 However **express** command-line tool available in [express-generator](www.npmjs.com/package/express-generator) can setup an application skeleton for us. It's a good way to get started if we are beginners as it's sets up a complete application structure with templates, public assets, configuration and more.

The default application skeleton that express generates consists of few directories and files designed to get us (developers) up and running in seconds. Below is the default application skeleton structure using EJS templates:

![Default application skeleton structure using EJS](https://dpzbhybb2pdcj.cloudfront.net/cantelon/Figures/08fig04_alt.jpg)

But the application's structure is entirely up to us and our team to create.

In the following sections, we are going to do the following

* Install Express globally with npm
* Generate the application
* Explore the application and install dependencies

Let's get started

First, install express-generator globally with npm

> `npm install -g express-generator`

Next, we can use the --help flag to see options available as shown in the following figure

![Express help](https://dpzbhybb2pdcj.cloudfront.net/cantelon/Figures/08fig06_alt.jpg)

### Generating the application

For this application, we use the -e (or --ejs) flag to use the EJS templating engine. 
We execute **`express -e shoutbox`**. 
A fully functional application is created in the **shoutbox** directory. It contains a package.json file to describe the project and its dependencies, the application file itself, the **public** file directories and a directory for route handlers.

### Exploring the application

If we open the package.json in an editor we can see the application dependencies as shown below 

![Generated package.json contents](https://github.com/OpenTechConsult/shoutbox/blob/master/public/images/package_json_content.png)



