## Running the server

To run the server, execute the following command from inside the project's root folder:

    sh runserver.sh

## Working on code

The main site's code is in the 'webapp' directory. All static assets are in a directory called `static, what a surprise. You probably don't want to edit anything in the `js` folder, but rather, make changes in the `jssrc` folder. It contains all our javascript source files. They'll be processed by the build script, which you can run by executing the following command:

    gulp javascript

## React and Flux

We use [ReactJS](facebook.github.io/react) for our UI. While the JSX syntax it uses may look daunting at first, it's awesome once you get the hang of it. 

Podato's frontend follows the [Flux architecture](http://facebook.github.io/flux/). It makes the flow of data through our application a lot easier to think about. There are many frameworks that that help with implementing Flux, we're using [McFly](https://github.com/kenwheeler/mcfly). 

## Talking to the API

Our API user [swagger](http://swagger.io) to make itself discoverable. We use [swagger-js](https://github.com/swagger-api/swagger-js). We're using an unstable, and largely undocumented version of this library, because it's the first version that supports npm. A lot of the details of the swagger client are abstracted away in `api.js`.

When you require() the `api.js` module, you'll get an object that exposes the API. For easy debugging, this object jis also made available on the `window.API` property. In your browser's javascript console you can call `API.help()` to get more information on how to use the API. The message will look something like this:

    operations for the 'users' tag
      * getUser: 

This means that there's a method for `API.users.getUser`. Now if you call `API.users.getUser.help()`, you'll get a message describing all the function's parameters. To make an API method, you'll call the function with the parameters as an object, and a callback function. For the getUser function, you'd call it as follows:

    API.getUser({userId: "s0meId"}, function(response){
        // response.obj contains the returned object.
    });