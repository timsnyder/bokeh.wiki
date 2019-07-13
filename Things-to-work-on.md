- [x] Finish [#925](/bokeh/bokeh/issues/925)
- [ ] Docs cleanup 2019
  * typos and formatting changes can go to [#8848](/bokeh/bokeh/issues/8448)
  * remove pointers to the gitter as a place to contact or at least add discourse
  * [#9049](/bokeh/bokeh/issues/9049)
  * Enhance documentation of BoxZoom tool to explain origin=center as enabling zoom-out
  * [tag: component: docs](https://github.com/bokeh/bokeh/labels/tag%3A%20component%3A%20docs)
- [ ] Add tests for Percent property in `bokehjs/tests/core/properties.coffee`
- [ ] BoxZoom zoom out capability [#3126](/bokeh/bokeh/issues/3126)
  * Consider [#4698](/bokeh/bokeh/issues/4698) dbl-click to reset
  * Was fixed but the docs could be improved.  User-guide doesn't say anything about it.
- [ ] Make pan&zoom tools configurable in the UI [#5135](/bokeh/bokeh/issues/5135)
  * pan and zoom should have selectable dimensions
  * wheel zoom should expose the ability to leave the center alone
- [ ] Clarify undo/redo doc [#3267](/bokeh/bokeh/issues/3267)
- [ ] Tool Icons [#3250](/bokeh/bokeh/issues/3250)
  * Does Shay or anyone want to draw new icons?
- [ ] [#4314](/bokeh/bokeh/issues/4314) fixup the integration tests to use models
- [ ] develop workflow for non @bokeh/core users to run the integration tests with Sauce
  * Setup Sauce ~~and Travis~~
  * ~~Is it possible to override the branch config from the upstream .travis.yml?~~
  * ~~Figure out whether "build pull requests" will cause my repo to build.~~
  * with a sauce account, I should be able to point to locally run Sauce tests results on SauceLabs and don't need Travis to be involved at all.
- [ ] [#5069](/bokeh/bokeh/issues/5069) 5069_add_docs_only_to_scripts_dev_environment. see also [[Local Offline Docs]]
  * [X] Improve dev_environment script to install conda, conda-build and have a docs mode
  * [ ] Make the readthedocs.org page redirect to bokeh.pydata.org and stop looking broken
  * [ ] Make htmlzip downloadable docs available from bokeh.pydata.org?
- [ ] [#4427](https://github.com/bokeh/bokeh/issues/4427) improve the dev bootstraping
  * [ ] make the script use meta.yaml
  * [ ] document it's use in the getting started page
- [ ] Custom 404 page [#4241](/bokeh/bokeh/issues/4241)
  * github has a good design https://github.com/bigol404
  * I'm thinking something sparse with the standard layout and a big 404 centered where the '0' is the bokeh icon, appropriately sized.
- [ ] Reorganize User Guide Pages [#4776](/bokeh/bokeh/issues/4776)
 - Is there a site profiling service that is friendly to FOSS projects that we could leverage to identify pages that should be broken up (load time is only one reason but it is probably the easiest to detect in an automated way).
    - http://tools.pingdom.com [example report](https://drive.google.com/file/d/1Tsr8NhDNMQ0ahboRZiubfekeV48YeGacFUJUkrZm5cxm8ErC6N6RtjmyhZcWC4hzgjhUR2LUsgcDYBd9/view?usp=sharing)
    - GTMetrix [example report](https://drive.google.com/file/d/0ByKMuhzvy6Y9VEhrYlljaXZKNFk/view?usp=sharing)
    - [Discussed in gitter on 9/17/16](https://gitter.im/bokeh/bokeh?at=57dbf82dc8af41d45f1e8894) and looped @bryevdv into email thread with Eric from pingdom
 - Conda's use of github interactive doc editing is pretty nice.  What are the reasons why bokeh doesn't make use of that?
    - Is conda using reST or MD?  GH has support for reST.
    - Does GH reST rendering use sphinx?
    - GH support for sphinx extensions?
    - Bokeh has quite a bit of "generated" content (i.e. the ref guide).  Might have to split the docs into human written repo and stuff that is generated from the code.
- [ ] The notebook race condition
  - [#4987](/bokeh/bokeh/issues/4987) has the JS code snippet that signals back into kernel in an asynchronous way that the JS has loaded alright.
  - would having a real nbextension for bokeh help?
  - I assume there is not a way to synchronously execute code in Kernel from the JS or they would have done that.
  - Just read through output_notebook() from the python side to learn how it works and see if you see anything.
  - There was a pull request for this and it was fixed in 0.12.2.
  - Read and understand the pull-request code.
- [ ] Document known limitations of test infrastructure
  - Running tests with `BOKEH_DEV` set will make them fail
  - examples and integration tests won't run in parallel? [see also #1326](/bokeh/bokeh/issues/1326)
     - Really, I've been running examples with `py.test $(SELENIUM_ARGS) --examplereport=$(call LOGNAME_MACRO,$@) -m "examples" -n $(NPROC) $(PYTEST_ARGS)`
- [ ] [#3933](https://github.com/bokeh/bokeh/issues/3933) create a happiness-like example in bokeh/bokeh
  - create the example
  - update user_guide/server
- Issue Labels to look through:
 - [tag: component: docs](https://github.com/bokeh/bokeh/labels/tag%3A%20component%3A%20docs)
 - [tag: starter](https://github.com/bokeh/bokeh/labels/tag%3A%20starter)
 - [tag: component: tests](https://github.com/bokeh/bokeh/labels/tag%3A%20component%3A%20tests)