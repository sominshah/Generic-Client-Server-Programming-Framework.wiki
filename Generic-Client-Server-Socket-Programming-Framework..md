# Abstract
* The name of the project is **Client-Server Programming framework**, a programming framework that can be used by programmers to exempt socket programming.
* The programmer will use this project, this project will have neither a UI nor any database. 
* Any programmer who wants to use this framework must import the framework's package. This package provides the capability to the programmer to create multiple servers and clients. 
* There is no requirement of coding for each server and client, that's why this framework provides rapid productivity. 
* Companies that are using this framework can provide their product to the customer in the minimum time limit, in the low cost and less programming effort. This programming Framework has built-in java technology. 
* The uses of this framework are very simple and understandable. Any programmer can use this framework without knowing the deep knowledge of socket programming in java language. 
* While using this framework if the programmer makes any mistake while applying annotation over their service then this framework generates a PDF file with a unique name to inform the programmer that what did he/she type wrong.
*  This project has enormous capability to build large networking applications and networking Systems. With the help of this framework, we can create our applications like Chat Applications and notification Systems.
* This framework uses multithreading to make the work fast. We can also create both the end client and server to achieve a bidirectional connection.
* This Framework has built with optimized coding to provide smooth and fast processing.
# Benefits of this Framework
* There is no need to Recruit extra Frasher average Programmers for building the applications based on networking.
* It Saves the cost of Software Products because the programmer's time is reducing, therefore the company can make a profit.
# Following technologies have been used during the implementation of this framework
Core java, multithreading in java, socket programming in java, reflection API, URL Classloader, itext-5, Regular Expression, Gradle, collection classes, file handling.
# Framework's Sourcecode
### See the Source code for the Server part [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/tree/master/Generic%20Client-Server%20Framework/nafServer/src/main/java/com/thinking/machines/nafServer)
### See the Source code for the Client part [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/tree/master/Generic%20Client-Server%20Framework/nafClient/src/main/java/com/thinking/machines/nafClient)
### See some common files used both server and client-side [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/tree/master/Generic%20Client-Server%20Framework/nafCommon/src/main/java/com/thinking/machines/nafCommon)
# How to use this framework
###  Download the jar file for implementing the server part from [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/blob/master/Generic%20Client-Server%20Framework/nafServer/build/libs/nafServer.jar)
### Download the jar file for implementing the Client part from [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/blob/master/Generic%20Client-Server%20Framework/nafClient/build/libs/nafClient.jar)
### Download the common jar file which will be used for both client and server-side from [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/blob/master/Generic%20Client-Server%20Framework/nafCommon/build/libs/nafCommon.jar)

### See the test case for server-side implementation [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/tree/master/Generic%20Client-Server%20Framework/nafServer/testcases/src/main/java/com/library)
### See the test case for client-side implementation [here](https://github.com/sominshah/Generic-Client-Server-Programming-Framework/tree/master/Generic%20Client-Server%20Framework/nafClient/testcases/src/main/java/com/Main)

# Following are some guidelines for the framework users
* For creating the Server instance, the Framework user has to import the package of the framework in the file in which he/she is writing the main function(Entry point function) for the server. The package is:**`com.thinking.machines.nafServer.*;`**
After creating the server's instance the programmer should call the main method named **'`startServer()`'** at Server-Side and Server will be able to receive the Request.
* For creating the client instance, the Framework User have to import the package of the framework in the class in which he/she is writing the main function in his/her client file.
After creating the Client's instance the client will be able to send the request.
For sending the Request the Framework provides a method named **'`process(String, Object[])`'**.
For example, 
               At the Server-side already contains a Service, named as add that takes multiple arguments and returns the Sum of those arguments,
               then at the Client Side a client have to use this service than the client will have to call the **`process(...)` ** method in such way:
                **`TMNafClient tm=new TMNafClient();`** //creating an instance of the client.
               Now Client is ready to Send the Request. call the following method to send the request.
                 `tm.process("/ServiceA/add",10,20);`
* Any Service, the programmer wants to keep at Server-side, Should properly be annotated and the file in which he/she is specifying the Service should import the following package: 
`com.thinking.machines.nafServer.annotation.*;`
After importing the framework's package the programmer should apply the annotation over the service that he/she wants to keep at Server Side.
The value of the annotation should be unique and case Sensitive.
For Example,
              _/* here we are applying the annotation **path** over the class **ServiceA**.*/_
``@Path("/ServiceA")``
`Class ServiceA`
`{`
`//Some methods the programmer wants to keep at Server side`
`}`
* While applying the Path annotation over any service the programmer ensures that the value annotation should not contain any special character except '/' and '-'. if the programmer gives any special character except '/' or '-', A PDF file will be generated in the working folder.





                


 