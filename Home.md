Welcome! The goal of this wiki is three-fold:

- Share the history, goals, and future of SignMeUp.
- Provide guides to developing and debugging the app.
- Provide guidelines for contributing to the project.

There's more to come, but for now, quick setup instructions below.

# Setup

First, install [Node](https://nodejs.org/en/), [Meteor](https://meteorjs.com/), and [MongoDB](https://www.mongodb.org/) on your computer. Next, go through the Meteor tutorials so you're familiar with the framework (it's really easy to get started!). The remaining steps are written for a Unix based system, but should be nearly identical for Windows.

Begin by cloning the repo: `git clone https://github.com/athyuttamre/signmeup.git`. Because we use Brown's SAML authentication, there's a few more hoops to jump through before we're good to go.

1. **Setup SSL, so the app runs with `https://` on your local machine.**

    To do so, we use the package [nourhardy:ssl](https://atmospherejs.com/nourharidy/ssl). This has already been included; all we need to do is set it up. 

    First, generate your own self-signed key and certificate using [this guide](https://devcenter.heroku.com/articles/ssl-certificate-self). Next, copy the `key.pem` and `cert.pem` files to the `private` folder within the app. Finally, rename `settings.json.template` to `settings.json` and insert the absolute paths to the key and certificate in this file. This should look like so:

    ```
    {
      .
      .
      .
      
      "ssl": {
        "absolutePathToKey": "/Users/athyuttamre/Desktop/signmeup/private/key.pem",
        "absolutePathToCert": "/Users/athyuttamre/Desktop/signmeup/private/cert.pem"
      }
    }
    ```

    To test that this works, run `meteor --settings settings.json --port 3100` and navigate to `https://localhost:3000` (note the `https://`) in your favorite browser. If the app loads up, congrats!

2. **Setup Brown's Shibboleth-based SAML authentication.**

    For this, we use the [athyuttamre:accounts-saml2](https://github.com/athyuttamre/accounts-saml2) package. This is an adapted version of [ritstudentgovernment:accounts-saml2](https://github.com/ritstudentgovernment/accounts-saml2), which is a wrapper around [passport-saml](https://github.com/bergie/passport-saml) and inspired by [natestrauser:meteor-accounts-saml](https://github.com/nate-strauser/meteor-accounts-saml). Check out the README there to learn more about some of the gotchas when developing with this package.

    To get started, you need to add an IdP cert to the app for validation purposes. Contact the lead developer or CIS for the value, and add it inside `settings.json`. Next, add an [entry in your hosts file](http://www.rackspace.com/knowledge_center/article/modify-your-hosts-file) for `127.0.0.1` to `local.cis-dev.brown.edu`.

3. **Run the app!**

    From the root directory of the app, run `meteor --settings settings.json --port 3100` and open `https://local.cis-dev.brown.edu:3000` in an _incognito window_. The app should run! To test out SAML authentication, click on `Sign In` in the nav bar to go through the login flow. Monitor the browser's console and your Terminal window for errors.

    The reason we recommend running in an incognito window is that this makes debugging SAML issues easier. If there's an issue, you can go through the same login flow again in a new incognito window, as opposed to having the provider remember your login session.

If you face any trouble, don't hesitate to email `signmeup-dev@lists.cs.brown.edu` and ask for help. Otherwise, forge ahead, my friend!

# Deploy

Deployment details are still being figured out. Stay tuned!