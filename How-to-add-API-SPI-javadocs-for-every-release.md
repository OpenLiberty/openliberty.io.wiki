Steps to check in API/SPI javadoc changes for every release:

1. Get the generated files from Harry Hoots or we can get it from here
        the base link for the official release builds: [Liberty GM build](https://wasrtc.hursley.ibm.com:9443/jazz/web/projects/WS-CD#action=com.ibm.team.build.viewDefinition&id=_ERqw4EEDEemKFI0xRbWJ_w) and under that you find the build that is tagged as 'gm' for the release, click on `Download` and search for these 2 files:

	`open-liberty-adoc.zip`
	`com.ibm.openliberty.javadoc.doc.jar`

	unzip these into a temp dir

2. `clone git@github.com:OpenLiberty/docs-javadoc.git`

* create a new branch off `prod`

* create a new folder name based on version for that release under modules/reference for example next release will be `modules/reference/23.0.0.7`

* from the unzip `com.ibm.openliberty.javadoc.doc.jar`, copy all the -javadoc folders into `modules/reference/23.0.0.7`

* `git add -A && git commit -m "api/spi javadoc for 23.0.0.7"`

* `git push`

* create PR, review & merge into `staging`

Skip step 3 (Chuck handles step 3 every release - has confirmed with Chuck)

3. `clone git@github.com:OpenLiberty/docs-generated.git` (this is a Chuck thing to do?)

* create a new branch off `v23.0.0.7-staging`

* from the unzip `com.ibm.openliberty.javadoc.doc.jar`

  * copy the `feature-nav-api-openliberty.adoc` & `feature-nav-api-openliberty.adoc` files into `modules/reference/partials`
  * copy all `.adoc` files (`api` and `spi` under `iframe` folder into `modules/reference/pages/javadoc`

* from the unzip `open-liberty-adoc.zip`

  * copy `nav/feature-nav.adoc` & `nav/config-nav.adoc` files into `modules/reference/partials`
  * copy all .adoc files under `feature` folder into `modules/reference/pages/feature`
  * copy all .adoc files under `config` folder into `modules/reference/pages/config`

* `git add -A && git commit -m "api/spi javadoc for 23.0.0.7"`

* `git push`

* create PR, review & merge

4. update `nav.doc` for `v23.0.0.7-staging` (David Mueller will take care of this?), follow this https://github.com/OpenLiberty/docs#editing-the-docs-navigation to add 

`include::reference:partial$feature-nav-api-openliberty.adoc[]`

`include::reference:partial$feature-nav-spi-openliberty.adoc[]`