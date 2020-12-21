# HTTPSync Server

## Introduction
The goal of this project is creating a webserver capable of processing incoming HTTP requests and responding accordingly. In this wiki, the main aspects of the project will be explained, including its features and the basic design structure. It is organized in the following sections:

- *Introduction*: The goal of the wiki and its sections are explained here.
- *Features*: The capabilities of the developed server are explained.
- *Design*: We mention several design decisions that were made along the project's development.
- *Libraries*: We list the libraries that were used, and links to their respective wiki pages/official pages are included.
- *Modules*: We explain the module subdivision of the project and include links to their wiki pages.
- *Conclusions*: The main ideas are summarized and possible future improvements are listed.


## Features
A web server with basic HTTP functionality has been implemented. These are its main features:

- Support for GET, POST and OPTIONS methods.
- Capability of sending arbitrarily large files as a response of a request.
- Implementation of HTTP version 1.1, which uses persistent connections. This saves up the overhead time that takes to establish several connections with the same client.
- Support for the following HTTP Status Codes:
    * 200 OK, for successful operations.
    * 304 Not Modified, if the file wasn't changed since its last request by the client.
    * 400 Bad Request, for malformed requests.
    * 404 Not Found, for non-existing resources.
    * 408 Request Timeout, in case the client hoards a connection and doesn't interact with it.
    * 500 Internal Server Error, in case something goes wrong internally.
    * 501 Not Implemented, if an unimplemented feature is requested.
- Implementation of a thread _pool_ to enable parallel processing of several client requests. Threads are created and pooled beforehand to save overhead time during the server runtime.
- Configuration file in which the user can tweak certain server parameters, such as the listening port, the server name, or the amount of threads. This is detailed in the [server usage](server-usage) wiki page. 
- Server-side interactive python3 or php script execution via CGI. The server receives with GET or POST the input parameters for the program, then runs the program and replies with its output. **The scripts should indicate end of output with a CRLF ("\r\n"), or the server will consider the output hasn't finished and will timeout.**
- Daemon mode: The server runs in the background and outputs to _syslog_.
- Robust to stalls: the server includes timeouts to prevent stalls due tu clients/CGI scripts not responding.
- Completely leak-free.

## Design

In this section the main design decisions will be listed.

1. Parallelism is implemented using a thread _pool_, so the server will launch the threads on startup, and then these will be responsible of accepting connections, processing requests and generating/sending replies. This is to avoid the overhead time and resources that would be required if we launched new threads with every connection. 

2. The HTTP standard doesn't exactly specify what it means to POST (_The actual function performed by the POST method is determined by the server and is usually dependent on the Request-URI._). This is what our server does:
    * If the requested resource is a script (_.py_ o _.php_), it will be run (with the supplied POST parameters as arguments, if any). The output of the program will be replied as plain text.
    * Otherwise, the resource will be sent without any further processing in the reply.

3. We use _select()_ to monitor file descriptors, allowing us to time their usage and prevent stalls. Socket timeout is set using _setsockopt()_.

4. When running scripts, if both _query string_ and _body_ parameters are supplied (we advice against this), those in the _query string_ will be used if the method is GET, and those in the body if the method is _POST_. The server doesn't run scripts with any other method.

## Libraries
These third-party libraries were used:

1. [picoHTTPparser](https://github.com/h2o/picohttpparser), for request parsing. It is included in the repository.
2. [libconfuse](https://github.com/martinh/libconfuse), for config file parsing. The library has to be installed in the system that compiles the server.

These own libraries were used:

3. [Socket library](libsocket), which manages sockets and file I/O through them.
4. [Thread library](libpoolthread), which manages the thread pool and parallelism.

## Modules
The project consists of the following modules:

1. [server](server): Main module, responsible of calling the other modules. It is also the one that outputs the result of every action to the _syslog_.
2. [daemon](daemon): Includes the procedure to invoke the program as a daemon.
3. [http_request](http_request): Processes requests and stores the data they hold, so that a reply can be crafted afterwards. 
4. [http_reply](http_reply): Receives request data and creates the corresponding reply.
5. [configfile](configfile): Reads the config file and sets the internal parameters accordingly.

### Test scripts
In the _scripts_ directory, some simple Python and PHP scripts are included, intended for testing the CGI functionality. There is a _instructions.md_ file with explanations there.

## Conclusions
A HTTP web server, capable of holding a webpage, has been successfully developed. It's correctness has been checked using a modern, standard browser. The server runs in the background as a daemon and can be configured. It supports parallelism for a greater performance.

As a future roadmap, these are some remaining features:

- Support for more status codes, such as information (1XX).
- Support for more methods such as PUT or DELETE.
- Dynamism in the thread pool, allowing the server to tweak the amount of threads depending on load. This functionality is currently partly implemented with a current working thread counter that could be easily used to detect high workloads.
- Adding resource monitoring/statistics to the server.
- Adding an interface that enables cookie usage, communicating with a database process to store each client's data.

