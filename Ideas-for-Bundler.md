Bundler is used by almost every Ruby developer, and manages the gem dependencies of almost every Ruby project. With that many users, there are many outstanding problems whose solution would help hundreds or thousands of developers on a daily basis. Many of these problems have planned solutions, but need dedicated time for implementation and handling all the inevitable edge cases. Other problems are well-known as problems, but do not have obvious solutions yet. Each project idea discusses any existing plans or partial work on that project so far.

Bundler has a core team of approximately 6 people at any given time, although it's typical that only 2-3 of those people are actively contributing at any given time. We also maintain an active group chat, shared with the Rubygems and Rubygems.org teams, allowing us to discuss and plan as needed. Every contributor is invited to join the group chat, and it can be an extremely useful resource when newer contributors have questions or need clarification. [André Arko](https://github.com/indirect), the Bundler team lead, is available for direct mentoring on any of these projects, with supplemental assistance from other members of the core team.

With that out of the way, let's dig in to the available project ideas:

#### Move the Bundler API back into RubyGems.org

Once upon a time, the dependency API used by Bundler and RubyGems was hosted on the RubyGems.org server. At some point, traffic went up too much, and the RubyGems.org of that time couldn't keep it working. The Bundler team re-implemented the API as [a Sinatra app][api] and moved it to Heroku.

Now that [Ruby Together](https://rubytogether.org) is paying for ops work on RubyGems.org, we want to re-implement the [Bundler API][api] on [the Rails app that provides RubyGems.org][rgorg]. Then we can stop managing two separate infrastructures, databases, and other headaches.

[api]: https://github.com/bundler/bundler-api
[rgorg]: https://github.com/rubygems/rubygems.org

* **Prerequisites**: Familiarity with Ruby, Sinatra, Rails
* **Programming skills needed**: Ruby
* **Estimated difficulty level**: medium
* **Potential mentors**: @indirect, @segiddins

#### Maintain Bundler: a very popular and widely-used open source project

Once an open source project has taken off and become popular and widely used, writing code and implementing new features has to take a back seat to accepting bug reports, assisting users, and ensuring that contributed changes work together without causing problems for a different set of users. This project idea basically consists of the chance to participate in the ongoing work of maintaining and administrating an extremely popular open source project. It will include triaging bug reports, updating documentation, managing fixes and features across multiple release branches, releasing new versions, and communicating with the public. This project is most suitable for students interested in continuing to work in open source, either as a hobby or a job, as they continue in their career as a software developer.

* **Prerequisites**: none
* **Programming areas include**: Ruby, but no prior experience required
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @TimMoore, @RochesterinNYC


#### Rebuild bundler.io, the Bundler website

The Bundler website, [bundler.io](http://bundler.io) contains most of the existing documentation for using Bundler. The website is built using [Middleman][1], a static site generator written in Ruby that offers a very similar environment to Rails. Goals for the site rebuild project include:

 - Automating the deploy process so that every commit to master is deployed immediately
 - Configuring the Heroku pipeline so every pull request is deployed and visible
 - Writing Ruby code to integrate the [generated man pages][2], replacing the [hand-written command pages][3].
 - Writing Ruby code to extract documentation examples and run them as part of the test suite, so that the documentation is guaranteed to always run successfully
 - Creating a table of contents page, add "previous" and "next" links to each page for navigation
 - Writing a new comprehensive tutorial for using Bundler in an application
 - Writing a comprehensive tutorial for using Bundler to create a gem, based on [radar's guide][guide]
 - Finishing a complete port of the site from Haml to Markdown
 - Implementing a new design
 - Creating a mobile-friendly, responsive layout
 - Organizing existing documentation into tutorials, guides, and API docs
 - Adding support for locales, so that the documentation site can be translated
 - Implementing in-site search

[1]: https://middlemanapp.com
[2]: http://bundler.io/v1.11/man/bundle-install.1.html
[3]: http://bundler.io/v1.11/bundle_install.html
[guide]: https://github.com/radar/guides/blob/master/gem-development.md

* **Prerequisites**: none
* **Programming areas include**: Ruby, HTML, CSS, JavaScript
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @andremedeiros, @RochesterinNYC


#### Plugin system

Historically, Bundler has only allowed new features to be implemented as part of the core Bundler project. After a few weeks of planning work, we're ready to start work on command plugins (like `bundle grep`), on source plugins (like `gem "rack", svn: "http://some-url.com"`), and on lifecycle hooks (pre-install, post-install, and others).

Declaring a plugin in the Gemfile should look something like this:

```
source "https://rubygems.org"

# Hook and command plugin names map to gem names:
plugin "foo" # this plugin is in gem "bundler-foo"

# Plugins have the same options that gems have, like :git and :source
plugin "bar", git: "https://github.com/bundler/bundler-bar.git"

# Source plugins will have to be installed and loaded in advance for us to be able to process the rest of the Gemfile. Let's declare up front that those plugin gems can't have any dependencies of their own, and that they have a different API, maybe something like this:

# this type option maps to the plugin named "bundler-source-svn"
source "svn://svnhub.com/name/repo", type: "svn" do
  gem "my-cool-gem"
end
```

Lifecycle hooks will be made available to Bundler plugins that are either installed by a user or listed in the Gemfile using the `plugin` syntax.

Bundler will need to require a specific file in those gems, probably `bundler-plugin.rb`, and allow plugins to use that file to register for lifecycle hooks. A sample `bundler-plugin.rb` file might look like this:

```ruby
Bundler.add_hook("after-install") do |gem|
  require 'plugin_stuff'
  PluginStuff.new.process_gem(gem)
end
```

As of 1.9, we have subcommands that are simply on the path, like a gem that provides an executable named `bundle-foo` will be invoked if you run `bundle foo bar`. This is for commands that we want to automatically download and install when you install a Gemfile.

I think the simplest possible implementation of this idea is JUST to install the gem. That would mean this card depends only on the ability to declare plugins in the Gemfile card: https://trello.com/c/xaMdMwmq


Source plugins are hard, because they have to be loaded before the rest of the gemfile can even be evaluated. To begin with, let's require that source plugins must have no dependencies, and must be declared a different way:

```
# this type option maps to the plugin named "bundler-source-svn"
source "svn://svnhub.com/name/repo", type: "svn" do
  gem "my-cool-gem"
end
```

We can evaluate the Gemfile once with only the `source` method defined, looking for `type` arguments so that we know what source plugins need to be downloaded, installed, and loaded before we can evaluate the entire Gemfile. We will still need to handle cases like `--local` when the source plugin isn't installed.

Source plugins will need to register themselves with Bundler, but we're not yet sure where the hooks are. Extracting the Path and Git code into source plugins that are simply included with Bundler would be a good start.

A few years ago, I wrote [a blog post with ideas for plugins](http://andre.arko.net/2012/07/23/towards-a-bundler-plugin-system/). There have been several tickets discussing plugins: [one](https://github.com/bundler/bundler/issues/1945) [two](https://github.com/bundler/bundler-features/issues/8) [three](https://github.com/bundler/bundler/issues/3463). There was also a GSoC project last year that produced [a proof-of-concept pull request](https://github.com/bundler/bundler/pull/3807), but the project did not reach completion.

* **Prerequisites**: Familiarity with Ruby and Bundler
* **Programming areas include**: Ruby (competence or willingness to learn)
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @indirect, @andremedeiros

#### Breaking changes for the 2.0 release

Bundler launched version 1.0 with an extremely strong promise of backwards-compatibility. Every version of Rubygems, every version of Ruby, and every Gemfile that worked with Bundler 1.0 still works with Bundler 1.8 today. Alongside that iron-clad commitment to backwards compatibility has been a strong commitment to forwards compatibility. Every single `Gemfile.lock` created by Bundler 1.8 is backwards compatible with every version of Bundler back to 1.0. All new features from 1.0 to 1.8 have been incremental additions, with no removals or deprecations.

As you can probably imagine, after a few years of this, there are several features we would dearly love to implement that do break backwards or forwards compatibility in some way. Those features are all slated for the Bundler 2.0 release, which will set the stage for the next few years of compatible and stable releases. Working on this project idea would mean some work implementing already-planned changes, some work planning and executing on new changes, and some work testing, interacting with the community, and making changes based on feedback given for preview releases.

* **Prerequisites**: Familiarity with Ruby and Bundler
* **Programming areas include**: Ruby (competence or willingness to learn)
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @andremedeiros

#### Add support for The Update Framework to Bundler and the new index format

Building on the [TUF project for Rubygems and Rubygems.org](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-RubyGems#support-the-update-framework-with-rubygems), add support to Bundler for TUF. This would include both testing integration (since Bundler uses Rubygems to download gems) and adding TUF metadata to the [new plaintext index format](https://gist.github.com/indirect/6305503) that has been implemented and is currently being integrated into Bundler, bundler.rubygems.org, and will soon be integrated into Rubygems and Rubygems.org.

* **Prerequisites**: Familiarity with Rubygems
* **Programming skills needed**: Competence in Ruby
* **Estimated difficulty level**: hard
* **Potential mentors**: @indirect, @bascule, @JustinCappos, @vladimir-v-diaz, @andremedeiros

#### Bundler and gem metrics, statistics, and analytics

Rubygems.org recently removed their download count analytics because they were too big of a maintenance burden for volunteers. A recent release of Bundler includes some metric information when it makes requests to the server, but the server doesn't do anything with it. By capturing that information, it would be possible to build a public dashboard of the Ruby ecosystem, including Ruby version usage, Ruby platform and interpreter popularity, Gemfile sizes, and the popularity of individual gems.

In addition, Bundler itself is currently uninstrumented. We are very interested in adding (optional, opt-in) metrics directly to Bundler, allowing the Bundler team to see how Bundler is used "in the wild". That information is invaluable when making decisions about future deprecations and feature additions. The infrastructure needed for this project has already been donated by Heroku and Librato, so we need someone who can work to develop, refine, and iterate on the metrics and analytics provided by Bundler.

* **Prerequisites**: Familiarity with Ruby, possibly metrics or instrumentation systems
* **Programming areas include**: Ruby, Sinatra, web development
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @andremedeiros

#### Add platform support to Bundler

Bundler tries to support multiple platforms (Java, Windows, Unix) and multiple interpreters (MRI, JRuby, Rubinius), with decidedly mixed results. At present, it is usually impossible to install a bundle that has been locked on a different platform. Adding proper platform support would mean separate lock files for each platform (when needed), and the ability to lock for a given list of platforms, instead of only the platform that Bundler is currently running on.

* **Prerequisites**: Familiarity with Ruby, Bundler, Rubygems, Linux?, Windows?, Java?
* **Programming areas include**: Ruby, cross-platform compilation
* **Estimated difficulty level**: hard to ???
* **Potential mentors**: @indirect, @RochesterinNYC