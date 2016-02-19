[Sidekiq](http://sidekiq.org) is a full-featured background job framework for Ruby.

### Historical Job Metrics

Sidekiq provides basic runtime metrics around jobs but you can do better!  Create a data model in Redis and a Web UI visualizing job execution and performance over time.

* **Prerequisites**: Familiarity with Ruby and Sidekiq
* **Programming areas include**: Ruby, concurrency
* **Estimated difficulty level**: easy to medium
* **Potential mentors**: @mperham

### Job Profiling

I want to profile jobs running in production.

* Can we profile a single job executing on a specific thread while other jobs execute normally on other threads?
* Can we get thread-specific CPU info?
* Can we get thread-specific memory allocation info?
* Would statistical profiling (where we profile X% of all executed jobs) be useful?  How would we aggregate and present that data to the developer in a useful form?

Ruby's not known for having simple, easy to use profiling tools, anything we can do to improve this situation will help.

* **Prerequisites**: Familiarity with Ruby and Sidekiq
* **Programming areas include**: Ruby, concurrency
* **Estimated difficulty level**: medium to hard
* **Potential mentors**: @mperham