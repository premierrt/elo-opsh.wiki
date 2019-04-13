Welcome to the elo-opsh wiki!
0. https://dzone.com/articles/4-ways-to-build-applications-in-openshift-1

1. tworzenie mojego image z moja aplikacja bazujac na image java? --> tworzy build w console
oc start-build bc/java-binary-build \
--from-file=./bootowy-jar-0.0.1-SNAPSHOT.jar \
--follow




rafal@rafal-VirtualBox:~/Pulpit/opsh$ oc start-build bc/java-binary-build \
> --from-file=./bootowy-jar-0.0.1-SNAPSHOT.jar \
> --follow
Uploading file "bootowy-jar-0.0.1-SNAPSHOT.jar" as binary input for the build ...
.......
Uploading finished
build.build.openshift.io/java-binary-build-1 started
Receiving source from STDIN as file bootowy-jar-0.0.1-SNAPSHOT.jar
Pulling image "docker-registry.default.svc:5000/openshift/java@sha256:78af15475eac13d2ff439b33a9c3bdd39147858a824c420e8042fd5f35adce15" ...
Using docker-registry.default.svc:5000/openshift/java@sha256:78af15475eac13d2ff439b33a9c3bdd39147858a824c420e8042fd5f35adce15 as the s2i builder image
==================================================================
Starting S2I Java Build .....
S2I source build with plain binaries detected
Copying binaries from /tmp/src to /deployments ...
... done

Pushing image docker-registry.default.svc:5000/spring-boot1-binary/java-binary-build:latest ...
Pushed 0/6 layers, 7% complete
Pushed 1/6 layers, 24% complete
Pushed 2/6 layers, 43% complete
Pushed 3/6 layers, 55% complete
Pushed 4/6 layers, 75% complete
Pushed 5/6 layers, 100% complete
Pushed 6/6 layers, 100% complete
Push successful


2. po wykonaniu jest:
rafal@rafal-VirtualBox:~/Pulpit/opsh$ oc get is
NAME                DOCKER REPO                                                              TAGS      UPDATED
java-binary-build   docker-registry.default.svc:5000/spring-boot1-binary/java-binary-build   latest    2 minutes ago


3. deployment
oc new-app java-binary-build --name=java-boot-test1

rafal@rafal-VirtualBox:~/Pulpit/opsh$ oc new-app java-binary-build --name=java-boot-test1
--> Found image 82fc102 (About an hour old) in image stream "spring-boot1-binary/java-binary-build" under tag "latest" for "java-binary-build"

    temp.builder.openshift.io/spring-boot1-binary/java-binary-build-1:a5a58876 
    -------------------------------------------------------------------------- 
    Platform for building and running plain Java applications (fat-jar and flat classpath)

    Tags: builder, java

    * This image will be deployed in deployment config "java-boot-test1"
    * Ports 8080/tcp, 8443/tcp, 8778/tcp will be load balanced by service "java-boot-test1"
      * Other containers can access this service through the hostname "java-boot-test1"

--> Creating resources ...
    imagestreamtag.image.openshift.io "java-boot-test1:latest" created
    deploymentconfig.apps.openshift.io "java-boot-test1" created
    service "java-boot-test1" created
--> Success
    Application is not exposed. You can expose services to the outside world by executing one or more of the commands below:
     'oc expose svc/java-boot-test1' 
    Run 'oc status' to view your app.

4. wystawienie na zewnatrz
 oc expose svc java-boot-test1

route.route.openshift.io/java-boot-test1 exposed


5. sprawdzenie
rafal@rafal-VirtualBox:~/Pulpit/opsh$ oc get route
NAME              HOST/PORT                                                                      PATH      SERVICES          PORT       TERMINATION   WILDCARD
java-boot-test1   java-boot-test1-spring-boot1-binary.1d35.starter-us-east-1.openshiftapps.com             java-boot-test1   8080-tcp    



TO_DO:
-Pipeline pobierajacy binarke z repo i budujacy wersje
-wrzucanie gotowego obrazu z repo opsh
-wrzucanie na podstawie docekerfile



