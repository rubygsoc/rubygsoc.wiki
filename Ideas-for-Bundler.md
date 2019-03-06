Bundler is used by almost every Ruby developer, and manages the gem dependencies of almost every Ruby project. With that many users, there are many outstanding problems whose solution would help hundreds or thousands of developers on a daily basis. Many of these problems have planned solutions, but need dedicated time for implementation and handling all the inevitable edge cases. Other problems are well-known as problems, but do not have obvious solutions yet. Each project idea discusses any existing plans or partial work on that project so far.

Bundler has a core team of approximately 6 people at any given time, although it's typical that only 2-3 of those people are actively contributing at any given time. We also maintain an active group chat, shared with the Rubygems and Rubygems.org teams, allowing us to discuss and plan as needed. Every contributor is invited to join the group chat, and it can be an extremely useful resource when newer contributors have questions or need clarification. [André Arko](https://github.com/indirect), the Bundler team lead, is available for direct mentoring on any of these projects, with supplemental assistance from other members of the core team.

With that out of the way, let's dig in to the available project ideas:

#### Maintain Bundler: a very popular and widely-used open source project

Once an open source project has taken off and become popular and widely used, writing code and implementing new features has to take a back seat to accepting bug reports, assisting users, and ensuring that contributed changes work together without causing problems for a different set of users. This project idea basically consists of the chance to participate in the ongoing work of maintaining and administrating an extremely popular open source project. It will include triaging bug reports, updating documentation, managing fixes and features across multiple release branches, releasing new versions, and communicating with the public. This project is most suitable for students interested in continuing to work in open source, either as a hobby or a job, as they continue in their career as a software developer.

* **Prerequisites**: none
* **Programming areas include**: Ruby, but no prior experience required
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, @RochesterinNYC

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
* **Potential mentors**: @indirect, @andremedeiros, @shayonj

#### Integrate functionality from `bun` into Bundler

The [`bun`](https://github.com/shime/bun) command provides a CLI interface to editing Gemfiles, allowing adding and removing gems in a given bundle, including managing what groups they are added into. It would be great for this functionality to be implemented inside Bundler itself. Porting the functionality into the Bundler codebase, adding tests, and including the new functionality in a release should take one student about one summer worth of work. 
A few commands have been already been implemented including [remove](https://github.com/bundler/bundler/pull/6513) and [change](https://github.com/bundler/bundler/pull/6597). Work on `canonical` and `change` commands are in progress. Ideas for new features are welcome!

* **Prerequisites**: Familiarity with Ruby, familiarity with Bundler a bonus
* **Programming areas include**: Ruby
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, bundler core team, @shayonj, @agrim123

#### Integrate `bootsnap` into Bundler

The Shopify project [bootsnap](https://github.com/Shopify/bootsnap) dramatically increases require speeds for gems that are in a specific Gemfile. It would be a fantastic improvement if Bundler users could all automatically get those speed improvements. After implementing Bootsnap inside Bundler, this project would involve releasing the feature behind an opt-in config flag, accepting feedback and bug reports from users, and continuing to refine support.

* **Prerequisites**: Familiarity with Ruby, familiarity with Bundler a bonus
* **Programming areas include**: Ruby
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @indirect, bundler core team, @shayonj

#### Refactor the Bundler CLI to use CLAide

Right now, Bundler uses `thor` for it's command line interface. `thor` brings a lot of baggage, and [CLAide](https://github.com/CocoaPods/CLAide) (used in CocoaPods) has a lot of niceties, such as plugins to generate autocomplete definitions, nicely colored command help, and nested output.

This project might involve adding features to CLAide (such as alias support and different strategies for processing flags), as well as [Cork](https://github.com/CocoaPods/Cork).

* **Prerequisites**: Familiarity with Ruby, familiarity with Bundler a bonus
* **Programming areas include**: Ruby
* **Estimated difficulty level**: easy
* **Potential mentors**: [@segiddins](https://github.com/segiddins), bundler core team