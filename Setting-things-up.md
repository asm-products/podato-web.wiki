Here's what you need to get started. If this list looks daunting, don't worry. If you've contributed to other projects, you probably already have many of this steps taken care of.

  1. You need Python. More specifically, we run on Python 2.7.6, (though lower versions within the 2.7 range will probably also work. If you're on a mac, you already have this. If not, you can find installation instructions [on Python's website].
  2. Install the [heroku toolbelt](https://toolbelt.heroku.com/)
  3. Install [pip](https://pip.pypa.io/en/stable/installing.html)
  4. (optional, but recommended) install [virtualen](https://virtualenv.pypa.io/en/latest/installation.html)
  5. (optional, but recommended) install [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/)
  6. Install [MongoDB](http://docs.mongodb.org/manual/installation/). OSX users, see the [OSX protip section](#osx-protip) for a handy way to make this step and the next one a lot easier. It also makes running MongoDB and redis easier.
  7. Install [Redis](http://redis.io/topics/quickstart)
  8. Using git, clone (a fork of) this repo to your local machine.
  9. If you followed steps 4 and 5, you can now easily create a virtual environment for this project by running `mkvirtualenv podato-web`. You can replace podato-web with any other name you like. Then, to enter the newly created environment, run `workon podato-web`.
  10. Now, from within the repository's root directory, run `pip install -r requirements.txt`, and let that run.
  11. Set up an .env file with the necessary options. Se the [Creating Your `.env` File](#setup-env) section.
  12. Start the server by running `foreman start`.

## Creating Your `.env` File <a name="setup-env" href="#setup-env">:link:</a>

A `.env` file contains variables that will be made available to the server as environment variables when the server starts. This file is kept out of the repository using `.gitignore`, because it contains sensitive data. Copy The following content into a new file called `.env`:

    PORT=8080
    DEBUG=1
    SECRET_KEY=a_random_string
    REDISTOGO_URL=redis://@localhost:6379/

    FACEBOOK_CONSUMER_KEY=a_facebook_app_id
    FACEBOOK_CONSUMER_SECRET=a_facebook_app_secret

    GOOGLE_CONSUMER_KEY=a_google_client_id
    GOOGLE_CONSUMER_SECRET=a_google_client_secret

    PODATO_WEB_CLIENT_SECRET=a_random_string


PORT is the port on which you want the server to listen. Theres some code that assumes the port to be 8080 on localhost.

SECRET_KEY and PODATO_WEB_CLIENT_SECRET should just be random strings. For local development, you could just leave the default value there.

FACEBOOK_CONSUMER_KEY and FACEBOOK_CONSUMER_SECRET contain facebook app credentials. The same goes for the GOOGLE variables. You can just leave them as-is if you don't intend to log in using ths service during development, but they must be present.

## Frontend developer setup <a name="frontend-setup" href="#frontend-setup">:link:</a>

To work on the frontend, you'll also need to have Node.js installed. Then, from the repository's root folder run `npm install` to install dependencies.

## OSX Protip! <a name="osx-protip" href="#osx-protip">:link:</a>

There's a great package manager for OSX called [Homebrew](http://brew.sh/). If you have that installed, you can install MongoDB using the command

    brew install mongodb

and redis using

    brew install redis

Now for the really great part. [LaunchRocket](https://github.com/jimbojsb/launchrocket) is a PrefPane, (a new screen for the System Preferences app) that allows you to easily start and stop services you've installed with homebrew.
![](https://photos-4.dropbox.com/t/2/AACxgJZaOpOsqSumo88Avq1bgZd1ffYzxu2KtfZl0SKmyg/12/12041395/png/32x32/1/1433415600/0/2/Screenshot%202015-06-04%2011.46.10.png/CLP53gUgASACIAMgBCAFIAYgBygBKAI/dgfaJdPe2E-5bPeXqDllR23qdfXwyEnLruoROojJxxk?size=1280x960&size_mode=2)