Our application's requirements will depend on the environment in which it's running. For example  we may need verbose logging when our application is in development, but leaner set of logs and gzip compression when it's in production.

In addition to environment-specific functionality configuration, we may want some application-level settings so Express knows what template engine we are using and where it can find the templates. Express let us also define custom configuration key/value pairs

## Setting environment variables

>To set environment variable in UNIX systems we can use this command:
>> **`$ NODE_ENV=production node app`**
>In Windows we can use the following command:
>> **` set NODE_ENV=production`**
>> **` node app`** <br>
>These environment variables will be accessible in our application via the **`process.env`** object.

Express has a minimal environment-driven configuration system, consisting of several methods, all driven by the NODE_ENV environment variable:

* app.set()
* app.get()
* app.enable()
* app.disable()
* app.enabled()
* app.disabled()

We'll learn how to use the configuration system to customize the way Express behaves and how to use this system for our own purposes throughout development?

Let's take a closer look at what _environment-based configuration_ means. Although the NODE_ENV environment variable originated in Express many other Node frameworks have adopted it as a means to notify the Node application which environment it's operating within, defaulting to **development**

