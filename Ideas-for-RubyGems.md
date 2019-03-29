### Support The Update Framework with RubyGems

[The Update Framework](http://theupdateframework.com/) is a way to verify and authenticate updates to packages. A partial implementation for RubyGems exists for both [RubyGems](https://github.com/square/rubygems/tree/tuf) and [RubyGems.org/Gemcutter](https://github.com/square/rubygems.org/tree/tuf). The goal of this project is to finish up the implementation and get it into a state where it could be deployed for the entire RubyGems ecosystem.

* **Prerequisites**: Familiarity with Ruby and RubyGems
* **Programming areas include**: Ruby
* **Estimated difficulty level**: likely hard
* **Potential mentors**: @indirect, @bascule?, @xaviershay?

### Add new kinds of Gem dependencies

There have been a number of requests over the years to add in additional gem dependency categories. A full summer would probably mean implementing 2 or more of these new types of dependencies.

* Optional Dependencies - these are dependencies that do not need to be
  satisfied and are possibly recommended during install.
    * https://github.com/rubygems/rubygems/issues/1404
    * https://github.com/rubygems/rubygems/issues/1266
    * https://github.com/rubygems/rubygems/issues/346
* Or dependencies - Where any number of gems can be listed in the dependency and
  at least one of them must be installed. This may overlap with at optional
  dependencies
    * https://github.com/rubygems/rubygems/issues/934
* Exclusion dependencies - This is where gem A depends on gem B and some of the
  functionality of gem B depends on gem C. The author of gem A doesn't need
  what is in gem C in order for gem B to work, and so doesn't want C to be
  installed.
    * https://github.com/rubygems/rubygems/issues/835
* Build/install dependencies - these are dependencies that are necessary for the
  correct installation of the gem itself. The main reason for this on is for gems with C extensions that use 
  ruby tools to do the build of the extension. Once
  the gem is installed, the build dependency is not necessary
    * https://github.com/rubygems/rubygems/issues/624
* Platform Dependencies - In the case of a gem with a dependency that was
  satisfied on linux by one gem, and on java by another and yet a third on
  windows this would allow the gem author to specify independent platform level dependencies. This is 
  effectively forking the dependency tree based upon
  RUBY_PLATFORM
    * https://github.com/rubygems/rubygems/issues/628
* Engine Dependencies - Currently this has high overlap with Platform
  dependencies, this is where the implementation of ruby makes a difference and not the operating system that is 
  the differentiator. This is effectively
  allowing branching of the dependency tree based upon RUBY_ENGINE
    * https://github.com/rubygems/rubygems/issues/722

Related, although not an entire summer project by itself, there is also:

* Ruby Engine Version - this is the case requires a minimum ruby version in
  order to perform. This is different than a gem dependency, it is more a
  generalization of required_ruby_version.
    * https://github.com/rubygems/rubygems/pull/1468
    * https://github.com/rubygems/rubygems/issues/1263

* **Prerequisites**: Familiarity with Ruby and RubyGems
* **Programming areas include**: Ruby
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @indirect, @copiousfreetime

### Updates to gem check --doctor

The `gem check` command validates installed gems. The `--doctor` option tries to repair broken gem installations. There could be a good advancement in `gem check --doctor` for more sanity checks on the installation situation of the installed gems.

* https://github.com/rubygems/rubygems/issues/184

* **Prerequisites**: Familiarity with Ruby and RubyGems
* **Programming areas include**: Ruby
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @indirect, @copiousfreetime, @shayonj

### Integrate functionality from `gem-web` into RubyGems gem CLI

The [`gem-web`](https://github.com/bitboxer/gem-web) command provides a CLI interface to opening a gem's links in browser, allowing opening documentation, source code and website of a ruby gem provided the links are listed in the gemspec. It would be great for this functionality to be implemented inside RubyGems `gem` command itself. Porting the functionality into the RubyGems codebase, adding tests, and including the new functionality in a release should take one student about one summer worth of work.

* **Prerequisites**: Familiarity with Ruby, familiarity with RubyGems a bonus
* **Programming areas include**: Ruby
* **Estimated difficulty level**: easy
* **Potential mentors**: @zoras

### Add autocomplete for rubygems.org search UI :mag: 

We use Elasticsearch for our [UI](https://rubygems.org/search/advanced) and [API](https://guides.rubygems.org/command-reference/#gem-search) search. A crucial missing feature is the autocomplete or Type-ahead feature in the UI search bar. We believe using [completion suggester](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-suggesters-completion.html) and JQuery should get the job done. However, you are free to choose an alternate Elasticsearch API and JavaScript library of your preference [[1](https://medium.com/wolox-driving-innovation/from-zero-to-hero-multimodel-autocompletion-search-with-elasticsearch-rails-3beff17fa8c6)][[2](https://hackernoon.com/elasticsearch-building-autocomplete-functionality-494fcf81a7cf)]. It would be very helpful if you can justify long term maintainability of the options you are using in your proposal in detail.

Bonus fake internet points for (Optional): 
 - Using vanilla Javascript instead of JQuery
 - Adding a [Javascript unit testing gem](https://www.sitepoint.com/integrate-jasmine-into-rails-for-solid-javascript-testing/) and writing Javascript tests.
 - Suggesting search history on search bar [focus](https://developer.mozilla.org/en-US/docs/Web/API/Element/focus_event).


Github Issue: [rubygems/rubygems.org#1246](https://github.com/rubygems/rubygems.org/issues/1246) 

* **Prerequisites**: Familiarity with Rails, Elasticsearch
* **Programming areas include**: Rails, Javascript/JQuery
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @sonalkr132

### Recursive tree view for gem dependencies :deciduous_tree:

Gem users can make a better-informed decision about gem to pick if they can see the complete list of (recursive) dependencies they will be adding to their project. rubygems.org [gem page](https://rubygems.org/gems/activerecord) shows the direct dependencies (listed in gemspec) and it is only the second [level](https://en.wikipedia.org/wiki/Tree_(data_structure)#level) of the dependency tree of the gem. Direct dependencies may further have their own dependencies. We should recursively find all the [transitive dependencies](https://en.wikipedia.org/wiki/Transitive_dependency) of a gem and show the tree view on a separate page. Github [fork view](https://github.com/rubygems/rubygems.org/network/members) and [npmgraph.an](http://npm.anvaka.com/#/view/2d/waterline) are examples of what the view may look like. You can also propose your own design for it.

Bonus Points for (Optional):
- Considering performance implication and suggesting ways to deal with it.

Github issue: [rubygems/rubygems.org#937](https://github.com/rubygems/rubygems.org/issues/937)

* **Prerequisites**: Familiarity with Rails, [Tree ADT](https://en.wikipedia.org/wiki/Tree_(data_structure))
* **Programming areas include**: Rails, CSS, JavaScript (Optional)
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @ecnelises, @sonalkr132
