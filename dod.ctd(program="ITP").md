A page explaining the WHOI-ITP (Woods Hole Oceanographic Institution's ice-tethered profiler) program is

https://www2.whoi.edu/site/itp/

and a page listing downloadable datasets is at

https://www2.whoi.edu/site/itp/data/

I think that, with some work, this page could be scanned to make an index.  But I think the first plan would be to let users examine that page to decide what ITP they want.  (I don't like scanning webpages because their format is so liable to change, making hours of work become irrelevant.)

Anyway, suppose the user wants data for profile number 130, named ITP130.  Then they would go to

https://www2.whoi.edu/site/itp/data/active-systems/itp130/

where there are links for both .Z and .zip files, either of which `dod.ctd("ITP", 130)` would download and then expand to get the actual file.  

Since the URL scheme is very simple, and since we already have code that can download zip files and extract relevant parts, I think it might not be too hard to add code so that `dod.ctd("ITP",130)` would work.

