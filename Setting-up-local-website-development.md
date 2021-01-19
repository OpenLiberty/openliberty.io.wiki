# Setting up environment for writing DRAFT blog posts
Also can be used to setup a local development environment when making changes to openliberty.io

## You will need the following tools installed on your system
- ruby
- gem
- node JS (https://nodejs.org/en/download/)

## Clone the website code
1. `git clone git@github.com:OpenLiberty/openliberty.io.git`
2. `cd openliberty.io`

## Install ruby libraries used by the website by running `gem` commands to install these libraries

1. `gem install jekyll -v 3.8.6`
2. `gem install jekyll-assets -v 2.4.0`
3. `gem install bundler jekyll-feed jekyll-asciidoc jekyll-include-cache coderay uglifier octopress-minify-html octokit`
4. `pushd gems/ol-target-blank`
5. `gem build ol-target-blank.gemspec`
6. `gem install ol-target-blank-0.0.1.gem`
7. `popd`


> **Note**: You can find these commands in the build scripts here:
https://github.com/OpenLiberty/openliberty.io/blob/master/scripts/build_gem_dependencies.sh
https://github.com/OpenLiberty/openliberty.io/blob/master/scripts/build_jekyll_maven.sh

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
- `jekyll s --host 0.0.0.0 --future --source src/main/content --config src/main/content/_config.yml,src/main/content/_dev_config.yml --drafts`
    > The `--drafts` flag is to include the `*.adoc` files in the `_drafts` folder. 
- Go to http://localhost:4000/blog/

# While the Jekyll server is running...
You can make changes to your `*.adoc`. When you make changes, monitor your terminal for messages saying 
`Regenerating: 1 file(s) changed at 2018-03-16 12:04:56 ...done in 13.638151 seconds.`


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


If you need any help setting up your local environment, please open an issue with steps you followed and errors seen in the console  (https://github.com/OpenLiberty/openliberty.io/issues/new).