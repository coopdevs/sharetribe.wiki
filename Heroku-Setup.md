Although setting up a Rails in on Heroku is rather straightforward, given Sharetribe runs on MySQL there are some extra steps to take.

Things not covered in this guide:

* Setting up object storage (Backblaze)
* Configuring Sphinx. It does not work out of the box in Heroku.
* Configuring Stripe. Although it'll be enabled you'll need to provide its API keys from Sharetribe's admin dashboard.

## Initial setup

### App creation

We won't go into much detail here. Essentially, create a Heroku app from the UI or through the CLI naming it "donalo-staging" and deploy to it running `git push heroku main`.  Alternatively, you can do that from the "Deploy" tab on the Heroku's app dashboard. See https://devcenter.heroku.com/articles/getting-started-with-ruby#deploy-the-app.

From the same dashboard tab, it's also recommended to enable automatic deploys from master, which will speed development.

### Stack

Because the old version of MySQL sharetribe runs on (5.7), we can't use the latest Ubuntu LTS, so the simplest way to solve the issue in Heroku without having to install a myriad of extra packages is to rely on Ubuntu 18. That's just a command away:

```sh
$ heroku stack:set heroku-18 -a donalo-staging
```

## Redis

Setting up Redis is very simple. You just need to search for "Redis" and install "Heroku Redis" from the Add-ons selector of the "Resources" tab.

## Installing MySQL

### Add-on

Heroku offers a managed PostgreSQL service but doesn't offer the same for MySQL.  We need to install it as an add-on from a third party. From the app's "Resources" section go find "JawsDB MySQL". It's free plan is very limited and we hit the thresholds pretty soon so unless you are very sure of what you are doing, pick the "Leopard Shared" plan at $10/month.

### Configuration

Once the DB is provisioned (should take seconds) you'll find a new env var named `JAWSDB_URL`. We need to provide that as `DATABASE_URL` for Rails to pick it up and connect to it. However, we need to specify the `mysql2` instead because that's where Rails picks the ActiveRecord adapter from. We can't copy it the provided URL blindly. 

Simply, pick the `JAWSDB_URL` value and append a 2 next to "mysql". You can do that from the CLI as follows:

```sh
$ heroku config:get JAWSDB_URL -a donalo-staging
$ heroku config:set DATABASE_URL="<value_returned_above_changing_protocol>" -a donalo-staging
```

## Buildpacks

Buildpacks are responsible for transforming deployed code into a build (what they call slug), which can then be executed on a dyno. Buildpacks are composed of a set of scripts, and depending on the programming language, the scripts will retrieve dependencies, output generated assets or compiled code, and more.

While Heroku does a great job at detecting an app's buildpack, multi-buildpack apps (unfortunately common) need to be configured by hand. At this point you may have the ruby one installed so it's only a matter of adding the offical nodejs buildpack on top:

```sh
$ heroku buildpacks:add --index 1 heroku/nodejs -a donalo-staging
```

And then, appending third-party buildpack to install the MySQL 5.7 client. Heroku's dynos don't come with that package. Install the following one:

```sh
heroku create --buildpack https://github.com/thoughtbot/heroku-buildpack-mysql.git -a donalo-staging
```

As a result, from the app's settings on your browser, you should see the following list:

* heroku/nodejs
* heroku/ruby
* https://github.com/thoughtbot/heroku-buildpack-mysql.git

You can always add and reorder them from the settings section from the app's dashboard.

Although [Using Multiple Buildpacks for an App](https://devcenter.heroku.com/articles/using-multiple-buildpacks-for-an-app) mentions

> The buildpack for the primary language of your app should always be the last buildpack in the list. This ensures that defaults for that primary language are applied instead of those for another language, and allows Heroku to correctly detect the primary language of your app.

we had no issue with the order of the buildpacks above.

## Env vars

There are a number of ENV vars you'll need to configure the app. First, you can provide the following running `heroku config:edit -a donalo-staging`.

```sh
max_image_filesize:             10000000
smtp_auth:                      login
smtp_domain:                    smtp.eu.mailgun.org
smtp_email:                     info@donalo.org
smtp_port:                      587
smtp_username:                  postmaster@donalo.org
stripe_private_key_pattern:     \Ask_test_.{24,200}\z
stripe_publishable_key_pattern: \Apk_test_.{24,200}\z
use_airbrake:                   true
```

Obviously, some others are secret and you'll have to find their values on the relevant third-party services. These are:

```sh
smtp_password: # Fetch it from Donalo's Mailgun account
app_encryption_key: # Custom key to encrypt Stripe's keys. Get one running `bundle exec rake secret`
google_maps_key: # Fetch it from Donalo's Google Cloud account
secret_key_base: # Rails key to sign cookies, among other things. You can generate one running `bundle exec rake secret`
```

## First deploy

Now that the DB is set up we need to fill it up. First, modify the `Procfile` replacing the release step with the following contents:

```
release: bundle exec rake db:structure:load; bundle exec rake db:seed
```

Now, deploy this branch running `git push heroku yourbranch:main`. This will create all the tables and fill them with the necessary rows to configure the app to behave as Donalo.

Now, go delete the branch you deployed from so you don't run those db commands again by mistake. You can now proceed with regular deploys from `master`.

## Manually confirming emails

The command `bundle exec rake db:seed` we manually ran above will add a couple of emails with `@example.com` for which we can't reach their inbox so confirming the invites needs to be done manually. You can do so with the following snippet from a Rails console:

```rb
> email  = Email.last # or whatever the email record you need
> email.confirmed_at = Time.now
> email.confirmation_token = nil
> email.save!

```

Alternatively, you could change the `db/seeds.rb` to provision to users using `@mailinator.com` rather than `@example.com`. That would let you read the emails.
