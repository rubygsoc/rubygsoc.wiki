Bundler is used by almost every Ruby developer, and manages the gem dependencies of almost every Ruby project. With that many users, there are many outstanding problems whose solution would help hundreds or thousands of developers on a daily basis. Many of these problems have planned solutions, but need dedicated time for implementation and handling all the inevitable edge cases. Other problems are well-known as problems, but do not have obvious solutions yet. Each project idea discusses any existing plans or partial work on that project so far.

Bundler has a core team of approximately 6 people at any given time, although it's typical that only 2-3 of those people are actively contributing at any given time. We also maintain an active group chat, shared with the Rubygems and Rubygems.org teams, allowing us to discuss and plan as needed. Every contributor is invited to join the group chat, and it can be an extremely useful resource when newer contributors have questions or need clarification. [André Arko](https://github.com/indirect), the Bundler team lead, is available for direct mentoring on any of these projects, with supplemental assistance from other members of the core team.

With that out of the way, let's dig in to the available project ideas:

#### Plugin system

Historically, Bundler has only allowed new features to be implemented as part of the core Bundler project. After a few weeks of planning work, we're ready to start work on command plugins (like `bundle grep`), on source plugins (like `gem "rack", svn: "http://some-url.com"`), and on lifecycle hooks (pre-install, post-install, and others).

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

#### Maintain Bundler: a very popular and widely-used open source project

Once an open source project has taken off and become popular and widely used, writing code and implementing new features has to take a back seat to accepting bug reports, assisting users, and ensuring that contributed changes work together without causing problems for a different set of users. This project idea basically consists of the chance to participate in the ongoing work of maintaining and administrating an extremely popular open source project. It will include triaging bug reports, updating documentation, managing fixes and features across multiple release branches, releasing new versions, and communicating with the public. This project is most suitable for students interested in continuing to work in open source, either as a hobby or a job, as they continue in their career as a software developer.

* **Prerequisites**: none
* **Programming areas include**: Ruby, but no prior experience required
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @TimMoore

#### Work on the new index format

As outlined in [a conference talk](https://vimeo.com/88941448) and two [blog](http://andre.arko.net/2013/12/09/extreme-makeover-rubygems-edition/) [posts](http://andre.arko.net/2014/03/28/the-new-rubygems-index-format/), there's a new index format planned for sharing gem metadata from rubygems.org to Rubygems and Bundler during gem installation. It fixes many existing problems, and paves the way for future features by adding arbitrarily extensible metadata to the index.

Working on this project would mean joining other Bundler team developers on a project that includes changes to Bundler, the Bundler API webapp (hosted on Heroku, written in Sinatra), the Rubygems client, and the Rubygems.org webapp (hosted on AWS, written in Rails). It would also mean improving the lives of everyone who uses Ruby for years to come, so that's pretty cool, too.

* **Prerequisites**: Familiarity with Ruby, Bundler, and Rubygems
* **Programming areas include**: Ruby (competence or willingness to learn)
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @indirect, @amitdotagarwal, @andremedeiros

#### Add support for The Update Framework to Bundler and the new index format

Building on the [above TUF project for Rubygems and Rubygems.org](#RubyGems), add support to Bundler for TUF. This would include both testing integration (since Bundler uses Rubygems to download gems) and adding TUF metadata to the [new plaintext index format](https://gist.github.com/indirect/6305503) that has been implemented and is currently being integrated into Bundler, bundler.rubygems.org, and will soon be integrated into Rubygems and Rubygems.org.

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
* **Potential mentors**: @indirect