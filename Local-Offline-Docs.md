 In [#5069](/bokeh/bokeh/issues/5069) a user asked how to get offline docs.  They have to work in an airgapped environment and the bokeh docs have dependencies on resources from CDNs.  Building them from source and serving them locally still requires going to the internet.

Things I've looked into:

## HTTrack Website Copier
Build the docs locally and then run HTTrack with
```
HTTrack3.48-22 launched on Sun, 25 Sep 2016 10:27:26 at http://localhost:5009/en/latest/index.html +*.png +*.gif +*.jpg +*.jpeg +*.css +*.js -ad.doubleclick.net/* -bokeh.pydata.org/*
(webhttrack -q -%i -iC2 http://localhost:5009/en/latest/index.html -O "/home/tsnyder/websites/local_bokeh_docs" -n -%P -N0 -s2 -x -p7 -D -a -K0 -c4 -%k -A25000 -F "Mozilla/4.5 (compatible; HTTrack 3.0x; Windows 98)" -%F "<!-- Mirrored from %s%s by HTTrack Website Copier/3.x [XR&CO'2014], %s -->" +*.png +*.gif +*.jpg +*.jpeg +*.css +*.js -ad.doubleclick.net/* -bokeh.pydata.org/* -%s -%u )
```

This seems to have stripped all of the Javascript content out of the docs.  They are browsable and the html content is there but all of the live plots are missing...

## wget -mk
Build the docs locally and then run `wget -mk http://localhost:5009/en/latest/index.html` from the directory where you want to make your locally browsable download.