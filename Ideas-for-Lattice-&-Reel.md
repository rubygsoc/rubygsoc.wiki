Work on [Celluloid](https://github.com/rubygsoc/rubygsoc/wiki/Ideas-for-Celluloid)'s future Web Framework ([Lattice](https://github.com/celluloid/lattice)) or its existing Web Server ([Lattice](https://github.com/celluloid/reel))
Mentor: [@digitalextremist](https://github.com/digitalextremist)

#### Lattice Sprint

Design and spike out [Lattice](https://github.com/celluloid/lattice), a Celluloid-based web framework, and example apps. Ideas should be taken from other actor-based web frameworks, including the Nitrogen framework on Erlang, and the Play/Spray frameworks on Scala. This could form the basis of, or be extracted from, the Celluloid console implementation.

## Reel

#### `0.7.0` Milestone 

Complete the already scheduled issues for this milestone:
* https://github.com/celluloid/reel/milestones/0.7.0

####  Enhancements

Examples of enhancement features needed:
* Add a session handler to Reel, with a concurrent hash of hashes. #[173](https://github.com/celluloid/reel/issues/173)
* Add multipart-form parsing to the server-side in both http.rb and Reel which would depend on it, for handling file-uploads and other multipart form data. #[149](https://github.com/celluloid/reel/issues/149)
