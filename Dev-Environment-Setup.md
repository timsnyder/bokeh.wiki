Eventually I'll share this back with the core team and possibly submit a PR to [the Developer Guide](http://bokeh.pydata.org/en/latest/docs/dev_guide.html).  This is just my attempt at collecting some notes as I try some things out.

# scripts/dev_environment
I have some enhancements to the dev_environment script in https://github.com/timsnyder/bokeh/tree/5069_add_docs_only_to_scripts_dev_environment

# Sauce Labs
Make sure that you sign up for [Open Sauce](https://www.saucelabs.com/signup/plan/OSS), not the free trial.  If you do happen to sign up for the free trial, submit a support ticket asking for your account to be switched to Open instead of free.  You will need to acknowledge that:

1. This account will only test open source software
2. My tests and associated assets (including test scripts) will be publicly accessible at all times.

# Using Sauce Connect
[The Bokeh Integration Tests Doc](http://bokeh.pydata.org/en/latest/docs/dev_guide/testing.html#screenshot-tests) talks about setting `SAUCELABS_USERNAME` and `SAUCELABS_API_KEY` environment variables.  Those ones work for the pytest Selenium SauceLabs driver but SauceConnect itself will use `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY`.  I don't see how the [travis_start_sauce_connect](https://raw.githubusercontent.com/travis-ci/travis-build/master/lib/travis/build/addons/sauce_connect/templates/sauce_connect.sh) function handles this but it's probably a good idea to set both.

## Sauce Connect on c9.io
[Cloud9 allows users to attach to up to 3 ports (8080-8082)](https://docs.c9.io/docs/multiple-ports).  By default SauceConnect will connect to a different port for it's http proxy.  I needed to pass the `-X` (also known as `--scproxy-port`) with one of the allowed ports for Sauce Connect to be able to work from my c9.io workspace.