###Prerequisites

* Git version 1.7.11.3 or higher
* Gradle 1.0-milestone-9 or higher

###Build Steps

* Install the latest [git](http://git-scm.com/book/en/Getting-Started-Installing-Git) and [gradle](http://gradle.org/installation) packages.

*  Get the Suro source from github

   ```sh
   git clone https://github.com/Netflix/suro.git
   ```

* Now, build Suro by executing the following in the directory where you pulled your sources.

    ```sh
    cd suro
    ./gradlew clean build
    ``` 

* You can find the following artifacts 
     * Suro core (./suro-client/build/libs/suro-core-XXX.jar )
     * Suro server (./suro-server/build/libs/suro-server-XXX.jar )
     * Suro client (./suro-client/build/libs/suro-client-XXX.jar )
     * Suro kafka sink (./suro-client/build/libs/suro-kafka-XXX.jar )