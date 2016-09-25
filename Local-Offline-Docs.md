 In [#5069](/bokeh/bokeh/issues/5069) a user asked how to get offline docs.  They have to work in an airgapped environment and the bokeh docs have dependencies on resources from CDNs.  Building them from source and serving them locally still requires going to the internet.

Things I've looked into:

## HTTrack Website Copier
Build the docs locally and then run HTTrack with
```
HTTrack3.48-22 launched on Sun, 25 Sep 2016 10:27:26 at http://localhost:5009/en/latest/index.html +*.png +*.gif +*.jpg +*.jpeg +*.css +*.js -ad.doubleclick.net/* -bokeh.pydata.org/*
(webhttrack -q -%i -iC2 http://localhost:5009/en/latest/index.html -O "/home/tsnyder/websites/local_bokeh_docs" -n -%P -N0 -s2 -x -p7 -D -a -K0 -c4 -%k -A25000 -F "Mozilla/4.5 (compatible; HTTrack 3.0x; Windows 98)" -%F "<!-- Mirrored from %s%s by HTTrack Website Copier/3.x [XR&CO'2014], %s -->" +*.png +*.gif +*.jpg +*.jpeg +*.css +*.js -ad.doubleclick.net/* -bokeh.pydata.org/* -%s -%u )
```

This seems to have stripped all of the Javascript content out of the docs.  They are browsable and the html content is there but all of the live plots are missing...

The missing plots had to do with something in the way `htserve` was serving the local mirror of the docs.  When I switched to using `python -m http.server 8005`, it was able to start loading the javascript for the page.  However, inside of the bokeh charts JS, we start reaching out to CDN again.  
```
/localhost_5009/en/latest/docs/gallery/bokeh-plot-c257831909f90b2ff92f12acb72fb0ab.js:          console.log("Bokeh: injecting CSS: https://cdn.pydata.org/bokeh/dev/bokeh-widgets-0.12.3dev4.min.css");
./localhost_5009/en/latest/docs/gallery/bokeh-plot-c257831909f90b2ff92f12acb72fb0ab.js:          Bokeh.embed.inject_css("https://cdn.pydata.org/bokeh/dev/bokeh-widgets-0.12.3dev4.min.css");
```

This time, I think that `BOKEH_RESOURCES=internal` might help us out.  I read through the [Environment Variables](http://bokeh.pydata.org/en/latest/docs/dev_guide/env_vars.html#devguide-envvars) again and noticed `BOKEH_RESOURCES=server`. That might cut way down on the size of the documentation on disk given all of the plots and it should work.  I rebuilt the docs using that and see it pulling the js from bokeh server instead.  When looking at BOKEH_RESOURCES, I also see `BOKEH_DOCS_CDN` and `BOKEH_DOCS_CSS_SERVER`.  Setting both of those to 'local' will probably help.

It does.  The plots are visible when you get past the links that aren't accessible but there are still the

I looked into this a bit more today and found the [BOKEH_DOCS_CDN](http://bokeh.pydata.org/en/0.12.2/docs/dev_guide/env_vars.html#bokeh-docs-cdn) and [BOKEH_DOCS_CSS_SERVER](http://bokeh.pydata.org/en/0.12.2/docs/dev_guide/env_vars.html#bokeh-docs-css-server) environment variables.

I was able to get a much better offline doc experience by building the docs locally with both of those variables set to 'local'.  A full recipe would look something like this:
```
# setup your environment to build all of Bokeh
cd $BOKEH_ROOT                          # i.e. the root of your clone
python setup.py develop --build_js
cd sphinx
export BOKEH_DOCS_CDN=local
export BOKEH_DOCS_CSS_SERVER=local
make clean all
make serve
```

I still see a few external resources being used.  

For example, the "Source Sans Pro" font from Google:
```
  <link href='https://fonts.googleapis.com/css?family=Source+Sans+Pro:400,600%7CNoto+Sans:400,700' rel='stylesheet' type='text/css'>
```
The jquery from google's CDN:
```
  <script src="//ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
```

I did notice that the BOKEH_DOCS_CSS_SERVER isn't obeyed everywhere because the 'dev_guide' page doesn't end up getting the theme.

## wget -mk
Build the docs locally and then run `wget -mk http://localhost:5009/en/latest/index.html` from the directory where you want to make your locally browsable download.

with only `-mk`, wget leaves CSS links to `https://fonts.googleapis.com/css?family=Source+Sans+Pro:400,600%7CNoto+Sans:400,700` but looking at the HTTrack source, it made them relative links and downloaded those as well.

Looking at the details of the plots on <http://bokeh.pydata.org/en/0.12.2/docs/user_guide/charts.html>, each one is in it's own `bokeh-chart-{{hash}}.js` file.  The HTTrack mirror downloaded all of those and they are available.