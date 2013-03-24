(work in progress...)

Right now there is no single build script or makefile to build Robomongo. I'm going to document current manual process that is used to build Robomongo from scratch, in order to provide community with overview of currently required steps to build Robomongo. I'm also hoping that this process will be improved in the same way as MongoDB did starting from 2.0 (before 2.0 many dependencies were required to be built separately, like boost and SpiderMonkey).

MongoDB is a main donor of various dependencies for Robomongo. Among them are `boost`, `SpiderMonkey`, `mongoclient` and `PCRE`. 

# Building MongoDB

### Prerequisites

1. [SCons](http://www.scons.org) &mdash; software construction tool

### Download MongoDB sources

    $ git clone git://github.com/mongodb/mongo.git
    $ cd mongo
    $ git checkout r2.4.0-rc0

Note checkout to `r2.4.0-rc0` revision. This is important, because we depend on several MongoDB source files. What's worse is that we also required to do some modifications to this files (you do not need to do any modifications, as long as you stick to currently supported revision - `r2.4.0-rc0`). 

### 