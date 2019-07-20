Eventually I'll share this back with the core team and possibly submit a PR to [the Developer Guide](http://bokeh.pydata.org/en/latest/docs/dev_guide.html).  This is just my attempt at collecting some notes as I try some things out.

# AWS Cloud9

Cloud9 was a company that provided a web-based IDE.  In 2016 they were bought by AWS and now the technology is [AWS Cloud9](https://aws.amazon.com/cloud9/).  This seems like an ideal way for me to work on open-source software while at work because I can access an AWS host via https yet keep the work I'm doing completely separate from my employer's network.

## Getting Started on AWSC9

Is pretty simple.  I'm not going to duplicate the [AWS Cloud9 User-Guide](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html) here, only document what I found useful for getting started on bokeh development.

When you create an AWS Cloud9 "Environment", you associate it with an EC2 instance.  Creating an EC2 instance via the AWS Cloud9 Environment Creation wizard creates an EC2 EBS instance.  This is great and easy to start from but you start out using 6-8GB of EBS storage.  [AWS Free-Tier](https://aws.amazon.com/free/) only lets you have 30GB total.  I don't need all of the system software to be in persistent storage.  I'm not going to use any of the system packages to do real work, and I'm not going to use `apt-get` or `yum` to install software I need for development.  I'm going to use [miniconda](https://docs.conda.io/en/latest/miniconda.html).  So I need to create my own custom EC2 instance and then connect it into an AWS Cloud9 environment.  My custom instance will be an instance-store image where all of the root filesystem is in the instance-store and mount an EBS volume for only the ubuntu user's home directory. [Understand instance-store vs EBS](https://aws.amazon.com/premiumsupport/knowledge-center/instance-store-vs-ebs/)

To create my custom instance, I followed:
1. [Creating an Instance-Store Backed AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-instance-store.html)
   * installed the ec2-ami-tools on my ubuntu EC2 image using `sudo apt install ec2-ami-tools` *instructions linked from above talked about downloading an rpm for Amazon Linux*
   * installed awscli using `conda install -c conda-forge awscli`
1. 

# scripts/dev_environment
I have some enhancements to the dev_environment script in https://github.com/timsnyder/bokeh/tree/5069_add_docs_only_to_scripts_dev_environment

# Sauce Labs
Make sure that you sign up for [Open Sauce](https://www.saucelabs.com/signup/plan/OSS), not the free trial.  If you do happen to sign up for the free trial, submit a support ticket asking for your account to be switched to Open instead of free.  You will need to acknowledge that:

1. This account will only test open source software
2. My tests and associated assets (including test scripts) will be publicly accessible at all times.

# Using Sauce Connect
[The Bokeh Integration Tests Doc](http://bokeh.pydata.org/en/latest/docs/dev_guide/testing.html#screenshot-tests) talks about setting `SAUCELABS_USERNAME` and `SAUCELABS_API_KEY` environment variables.  Those ones work for the pytest Selenium SauceLabs driver but SauceConnect itself will use `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY`.  I don't see how the [travis_start_sauce_connect](https://raw.githubusercontent.com/travis-ci/travis-build/master/lib/travis/build/addons/sauce_connect/templates/sauce_connect.sh) function handles this but it's probably a good idea to set both.

