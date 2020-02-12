[Async](https://github.com/socketry/async) is a new framework for Ruby which uses Fibers to improve concurrency.

#### Implement support for trailers in `Async::HTTP`.

We would like to add support for the `server-timing` trailer.

* **Prerequisites**: Understand HTTP/1 and HTTP/2 protocol.
* **Programming areas include**: Ruby.
* **Estimated difficulty level**: medium-high
* **Potential mentors**: @ioquatix

#### Implement (experimental) support for `RESP3` in `Async::Redis`.

Investigate and implement the `RESP3` protocol and expand the interface where required.

* **Prerequisites**: Understand Redis protocol.
* **Programming areas include**: Ruby.
* **Estimated difficulty level**: medium-high
* **Potential mentors**: @ioquatix

#### Refactor file notification libraries (rb-inotify, rb-kqueue).

It would be great to take the existing work done in these gems and rework them into async.

* **Prerequisites**: Understand file notification systems and system event mechanisms.
* **Programming areas include**: Ruby, C.
* **Estimated difficulty level**: medium
* **Potential mentors**: @ioquatix