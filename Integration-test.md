If you want to execute integration test you can use the maven user property -Dit

The following will start a new instance of Polopoly, import content and start Jetty, (p:start), execute the integration test and the end stop the server(p:stop)

Test classes are in a specific module pcmd-it, they are there to be shareable between all pcmd distributions. 

Example:

    $ cd pcmd-clients/10.14.0
    $ mvn clean verify -Dit