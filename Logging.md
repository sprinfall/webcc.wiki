## Log Control

Webcc's logging module was designed for best performance.

Given macro `WEBCC_ENABLE_LOG` defined or not, you can enable or disable the logging globally at compile-time. And by setting `WEBCC_LOG_LEVEL` to `0` to `4`, you can control above which level the logs will be logged.

There are five log levels defined in webcc:

```cpp
// Log levels.
#define WEBCC_VERB 0  // Similar to DEBUG in other projects.
#define WEBCC_INFO 1
#define WEBCC_WARN 2
#define WEBCC_ERRO 3
#define WEBCC_FATA 4
```

One important different from other logging libraries is that the level control is also at compile-time. For example, when you define `WEBCC_LOG_LEVEL` to `2` (`WARN`), the logs of `VERB` and `INFO` levels will be totally eliminated during preprocessing of the compiler.

### Configure With CMake

If you are using _CMake_, you can define the macros in your _CMakeLists.txt_:

```cmake
add_definitions(-DWEBCC_ENABLE_LOG)
add_definitions(-DWEBCC_LOG_LEVEL=2)
```

Take webcc's own CMake files as example, they are defined in the _CMakeLists.txt_ of the project root directory. And in order to configure dynamically, they are determined by corresponding CMake options/variables:

```cmake
option(WEBCC_ENABLE_LOG "Enable logging?" ON)
set(WEBCC_LOG_LEVEL "VERB" CACHE STRING "Log level (VERB, INFO, WARN, ERRO or FATA)")
```

The CMake options/variables have the same names as the macros even though they don't have to. The macros are then determined by:

```cmake
if(WEBCC_ENABLE_LOG)
    add_definitions(-DWEBCC_ENABLE_LOG)

    # Add definition of WEBCC_LOG_LEVEL according variable WEBCC_LOG_LEVEL.
    if(WEBCC_LOG_LEVEL MATCHES "^VERB$")
    	add_definitions(-DWEBCC_LOG_LEVEL=0)
    elseif(WEBCC_LOG_LEVEL MATCHES "^INFO$")
    	add_definitions(-DWEBCC_LOG_LEVEL=1)
    elseif(WEBCC_LOG_LEVEL MATCHES "^WARN$")
    	add_definitions(-DWEBCC_LOG_LEVEL=2)
    elseif(WEBCC_LOG_LEVEL MATCHES "^ERRO$")
    	add_definitions(-DWEBCC_LOG_LEVEL=3)
    elseif(WEBCC_LOG_LEVEL MATCHES "^FATA$")
    	add_definitions(-DWEBCC_LOG_LEVEL=4)
    endif()
endif()
```

### Configure With Visual Studio

If you manage projects with Visual Studio directly, you can define these two macros in Visual Studio's project properties dialog:

![VS Logging Preproc](https://github.com/sprinfall/webcc/blob/master/doc/wiki_images/vs_logging_preproc.png)

### Set Log Level Properly

During development, set log level to `VERB` to log as many as possible so that you can find more issues. But before release, please switch log level to at least `WARN` for better performance. Verbose logs consume a lot of memory, IO and CPU. Never enable `VERB` in a release!

## Log Format

For simplicity, the format of the logs is not configurable. It consists of the following fields:
```plain
Timestamp, Level, Thread ID, File Name, Line Number, Message
```
Each field is well aligned and formatted to achieve a beautiful display. See the following examples.

### Example: Server Side

The following logs are from [rest_book_server](https://github.com/sprinfall/webcc/tree/master/example/rest_book_server) example.

```csv
2018-07-13 10:26:13.527, INFO,  main,           http_server.cc,   45, Server is going to run...
2018-07-13 10:26:13.538, INFO,  8316,  http_request_handler.cc,   42, Worker is running.
2018-07-13 10:26:13.539, INFO, 11524,  http_request_handler.cc,   42, Worker is running.
...
2018-07-13 10:26:19.246, INFO,  main,           http_server.cc,   67, Accepted a connection.
2018-07-13 10:26:19.247, INFO,  main,           http_parser.cc,  117, Content length: 65.
2018-07-13 10:26:19.251, INFO,  main,           http_parser.cc,   66, HTTP headers parsed.
2018-07-13 10:26:19.252, VERB,  main,       http_connection.cc,   74, HTTP request:
    > POST /books HTTP/1.1
    > Content-Length: 65
    > Content-Type: application/json; charset=utf-8
    >
    > {
    >   "id" : "1",
    >   "price" : 12.300000000000001,
    >   "title" : "1984"
    > }

2018-07-13 10:26:19.253, VERB, 11524,       http_connection.cc,   82, HTTP response:
    > HTTP/1.1 201 Created
    >

2018-07-13 10:26:19.254, INFO,  main,       http_connection.cc,   99, Response has been sent back, length: 24.
2018-07-13 10:26:19.288, INFO,  main,           http_server.cc,   67, Accepted a connection.
2018-07-13 10:26:19.299, INFO,  main,           http_parser.cc,   66, HTTP headers parsed.
2018-07-13 10:26:19.300, VERB,  main,       http_connection.cc,   74, HTTP request:
    > GET /book/1 HTTP/1.1
    >

2018-07-13 10:26:19.306, VERB,  8316,       http_connection.cc,   82, HTTP response:
    > HTTP/1.1 200 OK
    > Content-Length: 65
    > Content-Type: application/json; charset=utf-8
    >
    > {
    >   "id" : "1",
    >   "price" : 12.300000000000001,
    >   "title" : "1984"
    > }

2018-07-13 10:26:19.312, INFO,  main,       http_connection.cc,   99, Response has been sent back, length: 151.
...
```

As you can see, the HTTP requests and responses are logged at level `VERB`, and they are indented by 4 spaces and a `"> "` prefix to improve the readability. The thread ID will be replaced by "main" if it's logged from main thread.

### Example: Client Side

The following logs are from [rest_book_client](https://github.com/sprinfall/webcc/tree/master/example/rest_book_client) example.

```csv
2018-07-13 10:26:19.246, VERB,  main,           http_client.cc,  135, HTTP request:
    > POST /books HTTP/1.1
    > Host: localhost:8080
    > Content-Length: 65
    > Content-Type: application/json; charset=utf-8
    >
    > {
    >   "id" : "1",
    >   "price" : 12.300000000000001,
    >   "title" : "1984"
    > }

2018-07-13 10:26:19.254, VERB,  main,           http_client.cc,  180, Socket async read handler.
2018-07-13 10:26:19.254, INFO,  main,           http_client.cc,  193, Read data, length: 24.
2018-07-13 10:26:19.255, INFO,  main,           http_parser.cc,   66, HTTP headers parsed.
2018-07-13 10:26:19.261, INFO,  main,           http_client.cc,  215, Finished to read and parse HTTP response.
2018-07-13 10:26:19.262, VERB,  main,           http_client.cc,  165, HTTP response:
    > HTTP/1.1 201 Created
    >
...
2018-07-13 10:26:19.288, VERB,  main,           http_client.cc,  135, HTTP request:
    > GET /book/1 HTTP/1.1
    > Host: localhost:8080
    >

2018-07-13 10:26:19.311, VERB,  main,           http_client.cc,  180, Socket async read handler.
2018-07-13 10:26:19.317, INFO,  main,           http_client.cc,  193, Read data, length: 82.
2018-07-13 10:26:19.325, INFO,  main,           http_parser.cc,  117, Content length: 65.
2018-07-13 10:26:19.326, INFO,  main,           http_client.cc,   30, Adjust buffer size according to content length.
2018-07-13 10:26:19.329, INFO,  main,           http_client.cc,   37, Keep the current buffer size: 1024.
2018-07-13 10:26:19.335, VERB,  main,           http_client.cc,  180, Socket async read handler.
2018-07-13 10:26:19.337, INFO,  main,           http_client.cc,  193, Read data, length: 69.
2018-07-13 10:26:19.341, INFO,  main,           http_parser.cc,   66, HTTP headers parsed.
2018-07-13 10:26:19.344, INFO,  main,           http_client.cc,  215, Finished to read and parse HTTP response.
2018-07-13 10:26:19.347, VERB,  main,           http_client.cc,  165, HTTP response:
    > HTTP/1.1 200 OK
    > Content-Length: 65
    > Content-Type: application/json; charset=utf-8
    >
    > {
    >   "id" : "1",
    >   "price" : 12.300000000000001,
    >   "title" : "1984"
    > }
...
```

## Initialize Logging

In your program, call macro `WEBCC_LOG_INIT()` to initialize the logging. E.g., the following example initializes logging to write to both console and file, the file path is the current directory (indicated by passing empty string to the first parameter), and the file will be overwritten instead of appended.

```cpp
#include "webcc/logger.h"

WEBCC_LOG_INIT("", webcc::LOG_CONSOLE_FILE_OVERWRITE);
```

Constant `LOG_CONSOLE_FILE_OVERWRITE` is actually a combination of several mode flags:
```cpp
const int LOG_CONSOLE_FILE_OVERWRITE = LOG_CONSOLE | LOG_FILE | LOG_OVERWRITE;
```

And the flags are defined as `enum` values:
```cpp
enum LogMode {
  LOG_FILE        = 1,  // Log to file.
  LOG_CONSOLE     = 2,  // Log to console.
  LOG_FLUSH       = 4,  // Flush on each log.
  LOG_OVERWRITE   = 8,  // Overwrite any existing log file.
};
```
