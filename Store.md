The store is a container that holds the current [[state]] and all business logic used to produce it.

The store can be instructed to do things by issuing [[commands]] to it.
The [[commands]] will run through [[transformers]] to produce [[results]].
Finally [[results]] are run through [[reducers]] to produce a stream of [[state]]s.

This stream of [[state]]s can be observed to render the application.

A store is created using the [[Store DSL]].
