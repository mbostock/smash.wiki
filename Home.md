Say you’re making something with [D3](http://d3js.org), [TopoJSON](https://github.com/mbostock/topojson) and [Queue](https://github.com/mbostock/queue). Here’s how to **smash** together a minimal JavaScript library bundle with only the parts you need.

First, use [NPM](https://npmjs.org/) to install the various modules you need. (If you don’t have `npm` installed already, you can use [Homebrew](http://mxcl.github.com/homebrew/) or the [official installer](http://nodejs.org/).) In addition to the modules mentioned above, you'll need the [SMASH](https://github.com/mbostock/smash) and [UglifyJS](https://github.com/mishoo/UglifyJS2) modules:

```bash
npm install d3 topojson queue-async smash uglify-js
```

You can instead put this in a package.json and `npm install`:

```json
{
  "name": "anonymous",
  "version": "0.0.1",
  "dependencies": {
    "d3": "3",
    "queue-async": "1",
    "smash": "0.0",
    "topojson": "0.0",
    "uglify-js": "2"
  }
}
```

Next, create a [Makefile](http://bost.ocks.org/mike/make/). Inside, define a variable called `LIBRARY_FILES` that lists all of the files that you need. We’re including all of TopoJSON and Queue (because they’re small enough to be single modules), but only the specific parts of D3 that we need; i.e., the parts of D3 that we refer to directly from our loading HTML file. For example, if we use `d3.json`, then we’ll need to include D3’s xhr/json.js as a dependency.

```Makefile
LIBRARY_FILES = \
	node_modules/d3/src/start.js \
	node_modules/d3/src/arrays/map.js \
	node_modules/d3/src/arrays/nest.js \
	node_modules/d3/src/format/format.js \
	node_modules/d3/src/geo/conic-conformal.js \
	node_modules/d3/src/geo/path.js \
	node_modules/d3/src/geom/quadtree.js \
	node_modules/d3/src/layout/force.js \
	node_modules/d3/src/scale/sqrt.js \
	node_modules/d3/src/selection/selection.js \
	node_modules/d3/src/transition/transition.js \
	node_modules/d3/src/xhr/json.js \
	node_modules/d3/src/end.js \
	node_modules/topojson/topojson.js \
	node_modules/queue-async/queue.js
```

Then, add a rule for building lib.js by smashing together these files and then minifying them with UglifyJS:

```Makefile
lib.js: $(LIBRARY_FILES)
	node_modules/.bin/smash $(LIBRARY_FILES) > $@.tmp
	node_modules/.bin/uglifyjs $@.tmp -c -m -o $@
	@rm $@.tmp
```

To run the rule, type this into the terminal:

```bash
make lib.js
```

That’s it! Now you can `<script src="lib.js"></script>` and have access to all your modules! Since the modules won’t change unless you update them or add new dependencies, you don’t need to rebuild the library bundle during normal development. (You could combine your own code into this bundle, but this may not be worth the effort if your code size is small compared to the libraries on which you depend.)