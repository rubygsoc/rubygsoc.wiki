### Support The Update Framework with RubyGems

[The Update Framework](http://theupdateframework.com/) is a way to verify and authenticate updates to packages. A partial implementation for RubyGems exists for both [RubyGems](https://github.com/square/rubygems/tree/tuf) and [RubyGems.org/Gemcutter](https://github.com/square/rubygems.org/tree/tuf). The goal of this project is to finish up the implementation and get it into a state where it could be deployed for the entire RubyGems ecosystem.

* **Prerequisites**: Familiarity with Ruby and RubyGems
* **Programming areas include**: Ruby
* **Estimated difficulty level**: likely hard
* **Potential mentors**: @indirect, @bascule?, @xaviershay?

### Add two-factor authentication to RubyGems.org and `gem push`

Today, RubyGems.org accounts to not offer any type of 2FA. This project would involve adding support for 2FA to both the RubyGems.org Rails app and the `gem` command-line tool. Some examples of existing 2FA for command-line tools includes [npm 2fa](https://docs.npmjs.com/getting-started/using-two-factor-authentication) and [heroku 2fa](https://devcenter.heroku.com/articles/two-factor-authentication). Something similar to those would be ideal. At a minimum, that would involve a user flow to request adding 2FA, confirm the account password, display a QR code for scanning, confirm a valid code, and then update the user record in the database. It will also mean adding support to `gem push` for accounts that have 2FA.

* **Prerequisites**: Familiarity with Ruby
* **Programming areas include**: Ruby
* **Estimated difficulty level**: easy to medium (easier if experienced with RubyGems and/or Rails)
* **Potential mentors**: @indirect, @dwradcliffe, @shayonj, the rubygems and rubygems.org teams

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
  what is in gem C in order for gem C to work, and so doesn't want C to be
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