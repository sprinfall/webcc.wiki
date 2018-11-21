## Integrate By CMake

TODO

## Integrate By Visual Studio

If you don't want to use CMake, you can copy the `webcc` folder directly into your project to integrate.
But the following changes will be necessary:
- Create a file `config.h` by copying `config.h.example`, change the macros about logging accordingly.
- If you don't need SSL clients, delete all the files with names containing "ssl" (e.g., `http_ssl_client.h`).
- If you don't need SOAP, delete all the files with names starting with "soap". (e.g., `soap_message.h`).
- Now create a static library project named _webcc_ in _Visual Studio_ with the remaining files.
- Add the include path of _Boost_ in _Visual Studio_ for this project.
- Add webcc project's parent directory to the _Additional Including Directories_ of your solution. This is for including webcc headers with a prefix, e.g., `#include "webcc/rest_client.h"`.
- Add the following definitions to the project properties page: **C/C++ -> Preprocessor -> Preprocessor Definitions**.

```
_WIN32_WINNT=0x0601
BOOST_ASIO_NO_DEPRECATED
```
The first one is needed by Asio. `0x0601` means Win7, should be OK even you develop with Win10.
