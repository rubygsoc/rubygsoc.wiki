### Add gem owner add and remove in web UI of rubygems.org

`gem owner -a/r` [command](https://guides.rubygems.org/command-reference/#gem-owner) is used to add or remove owners by an email. This method requires that the user has the `gem` CLI configures on a host.
Option of adding and removing owners through the web UI would facilitate friction-less transfer of gem ownership. To avoid spamming, adding a new owner would require a confirmation from the user being added. We will update the existing [`POST - /api/v1/gems/[GEM NAME]/owners`](https://guides.rubygems.org/rubygems-org-api/) to follow the same process where a confirmation is required. Additionally,
We will make owner add/remove events notifiable, ie users can opt-in to receive email notification about ownership changes of a gem. 

We are also hoping to add a new flow for ownership transfers, where users can make `ownership request` for any gem with less than 100_000 downloads and older than 12 months updated at time. When a gem owner approves an ownership request, the requester would be added as an owner to the gem. Gem owners who are looking for new maintainers/owners would be able to request `ownership application`. These application will be searchable and listed on a site wide link.

* **Related**: [#2044](https://github.com/rubygems/rubygems.org/issues/2044), [#725](https://github.com/rubygems/rubygems.org/issues/725), [#1842](https://github.com/rubygems/rubygems.org/pull/1842)
* **Prerequisites**: Familiarity with Ruby
* **Programming areas include**: Ruby
* **Estimated difficulty level**: medium
* **Potential mentors**: @sonalkr132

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

### Support The Update Framework with RubyGems

[The Update Framework](http://theupdateframework.com/) is a way to verify and authenticate updates to packages. A partial implementation for RubyGems exists for both [RubyGems](https://github.com/square/rubygems/tree/tuf) and [RubyGems.org/Gemcutter](https://github.com/square/rubygems.org/tree/tuf). The goal of this project is to finish up the implementation and get it into a state where it could be deployed for the entire RubyGems ecosystem.

* **Prerequisites**: Familiarity with Ruby and RubyGems
* **Programming areas include**: Ruby
* **Estimated difficulty level**: likely hard
* **Potential mentors**: @indirect, @sonalkr132, @xaviershay