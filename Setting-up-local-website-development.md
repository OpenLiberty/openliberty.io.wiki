# Setting up environment
Also can be used to setup a local development environment when making changes to openliberty.io

## You will need the following tools installed on your system
- ruby
- gem
- node JS (https://nodejs.org/en/download/)

## Clone the website code
1. `git clone git@github.com:OpenLiberty/openliberty.io.git`
2. `cd openliberty.io`

## Install ruby libraries used by the website by running `gem` commands to install these libraries
> **Note** If you run into issues installing gems, it is recommended to get RVM for Ruby management on your local machine. Run `\curl -sSL https://get.rvm.io | bash -s stable --ruby` to install RVM and then run `rvm install 2.5.7` and `rvm use 2.5.7 --default` to use the version of Ruby that the website uses.

1. `gem install jekyll -v 3.8.6`
2. `gem install jekyll-assets -v 2.4.0`
3. `gem install bundler jekyll-feed jekyll-asciidoc jekyll-include-cache coderay uglifier octopress-minify-html octokit`
4. `pushd gems/ol-target-blank`
5. `gem build ol-target-blank.gemspec`
6. `gem install ol-target-blank-0.0.1.gem`
7. `popd`


> **Note**: You can find these commands in the build scripts here:
https://github.com/OpenLiberty/openliberty.io/blob/prod/scripts/build/ruby_install.sh
https://github.com/OpenLiberty/openliberty.io/blob/prod/scripts/build/jekyll.sh

## (Optional) Turn off JavaScript/CSS/HTML minification for performance

In `openliberty.io/src/main/content/_config.yml` set these values to false, `css`, `js`, `minify_html`.  The result should look like

```
assets:
  compress:
    css: false
    js: false

env: production
minify_html: false
```

Run the Jekyll server locally
- ./scripts/jekyll_serve_dev.sh
- Go to http://localhost:4000/ to see the home page.

# While the Jekyll server is running...
You can make changes to index.html. When you make changes, monitor your terminal for messages saying 
`Regenerating: 1 file(s) changed at 2018-03-16 12:04:56 ...done in 13.638151 seconds.`
Once it's done updating, view your changes on http://localhost:4000/.


# Example of starting Jekyll and making an `*.adoc` change
```
~/work/sandboxes/openliberty.io/src/main/content  (blogSpacingAltText)# jekyll s --drafts
Configuration file: ~/work/sandboxes/openliberty.io/src/main/content/_config.yml
            Source: ~/work/sandboxes/openliberty.io/src/main/content
       Destination: ~/work/sandboxes/openliberty.io/src/main/content/_site
 Incremental build: disabled. Enable with --incremental
      Generating...
                    done in 23.506 seconds.
 Auto-regeneration: enabled for '~/work/sandboxes/openliberty.io/src/main/content'
    Server address: http://127.0.0.1:4000/
  Server running... press ctrl-c to stop.
      Regenerating: 1 file(s) changed at 2018-03-16 12:04:56
```

# To clone guides:
1. First, ensure ruby is installed on your machine
2. Run `ruby ./scripts/build/clone_guides.rb`

# To clone docs:
- Run `git clone git@github.com:OpenLiberty/docs.git`

# To build Docs locally (separate from Jekyll)
First, install node version v12.18.3 on your system, then run:
1) npm i -g http-server
2) npm install -g @antora/site-generator-default@2.3.3
3) ./scripts/build_antora_dev.sh --update (note: if you want to run locally as a production env then do  PROD_SITE=true ./scripts/build_antora_dev.sh --update)
4) the above script run for about 30', at the end you would see something like
```
Starting up http-server, serving src/main/content/docs/build/site

http-server version: 14.1.0

http-server settings: 
CORS: disabled
Cache: 3600 seconds
Connection Timeout: 120 seconds
Directory Listings: visible
AutoIndex: visible
Serve GZIP Files: false
Serve Brotli Files: false
Default File Extension: none

Available on:
  http://127.0.0.1:8080
  http://192.168.86.249:8080
  http://9.77.141.183:8080
Hit CTRL-C to stop the server
```

5) Go to http://localhost:8080/docs/22.0.0.1 to see docs page.
6) To clean out caching data, delete build & public folders under src/main/content/antora_ui/ 

# Other:
1. Antora templates https://docs.antora.org/antora-ui-default/templates
2. Handlebars https://handlebarsjs.com

#
If you need any help setting up your local environment, please open an issue with steps you followed and errors seen in the console  (https://github.com/OpenLiberty/openliberty.io/issues/new).