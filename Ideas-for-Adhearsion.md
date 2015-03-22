Adhearsion is a full-featured framework for the development of applications which interact with or control voice communications. 

See the Adhearsion GSoC page: http://adhearsion.com/gsoc

## nio4r

nio4r is a portable evented I/O library with separate backends for both CRubies (MRI, rbx, based on libev) and JRuby (based on Java NIO).

#### Filesystem monitoring support

Both libev and Java NIO2 have APIs for evented filesystem monitoring. However, nio4r does not presently expose these APIs into Ruby.

This project would involve creating an abstract filesystem monitoring API that interacts with `NIO::Selectors` in a generic way and exposes the some API on both CRuby and JRuby. This would allow filesystem monitoring within the same event loop as other nio4r events.

* **Prerequisites**: Familiarity with C and Java
* **Programming areas include**: Ruby, evented I/O
* **Estimated difficulty level**: medium
* **Potential mentors**: @bascule