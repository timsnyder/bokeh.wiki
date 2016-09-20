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

# Using Cloud9 IDE
http://c9.io is pretty nice and might be an easy way to bootstrap new contributors into the project, expecially at events like SciPy sprints.  This summer, a couple of the people who hung out at the sprints spent at least an hour installing stuff to get things to build locally.  Cloud9 could (possibly) reduce this to a pushbutton operation.

## Developing Bokeh in a Free Workspace
Ideally, we could get something to work in a "free" sized workspace.  Currently (14SEP16), the free size has 512MB RAM and 2GB disk

### Installing the full set of deps and sampledata takes more than 2GB
I'll probably look into a "minimal" setup (documenting the limitations) that would enable a user to get in and at least get something started during a sprint.

I put this section in before I even had the sampledata...

### Examples tests won't run in 512MB of RAM
@birdsarah said in the gitter that she doesn't think people really run those locally.  So, maybe this isn't a showstopper.

### BokehJS unit tests are flaky 512MB of RAM
When I started running the unit tests, I noticed that various tests would randomly timeout.  Increasing the timeout for all tests to 10000 ms didn't help.  Increasing the memory to 1GB, I couldn't get them to fail.


### Building the docs
```
Sphinx error:
Unable to generate Bokeh plot at /home/ubuntu/workspace/sphinx/source/docs/gallery/ggplot_density.rst:12:Invalid DISPLAY variable
make: *** [html] Error 1
```
Okay.  So something wants to display to X.  Looks like I need to have xvfb running.

### Keeping it Tested
Ideally, we would "eat our own dogfood" (i.e. at least someone who regularly develops stuff would use  c9.io) so that new cloned workspaces would just work out of the box.