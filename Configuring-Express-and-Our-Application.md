Our application's requirements will depend on the environment in which it's running. For example  we may need verbose logging when our application is in development, but leaner set of logs and gzip compression when it's in production.

In addition to environment-specific functionality configuration, we may want some application-level settings so Express knows what template engine we are using and where it can find the templates. Express let us also define custom configuration key/value pairs

## Setting environment variables

>To set environment variable in UNIX systems we can use this command:
>> **`$ NODE_ENV=production node app`**
>In Windows we can use the following command:
>> **` set NODE_ENV=production`**
>> **` node app`** <br>
>These environment variables will be accessible in our application via the **`process.env`** object.