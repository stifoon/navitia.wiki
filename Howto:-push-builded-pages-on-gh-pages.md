Wanna feed http://stifoon.github.io/navitia with navitia slate

* Build slate
"bundle exec middleman build --verbose"
* Save ~/navitia/documentation/slate/build in tmp directory
* in ~/navitia
"git checkout gh-pages"
* empty ~/navitia/
* copy tmp directory in ~/navitia/
* git add --all / git commit
* git push origin gh-pages

