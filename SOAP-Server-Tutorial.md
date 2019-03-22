Suppose you want to provide a calculator web service just like the one from [ParaSoft](http://ws1.parasoft.com/glue/calculator.wsdl).

Firstly, create a class `CalcService` which is derived from `webcc::SoapService`, override the `Handle` method:
```cpp
// calc_service.h

#include "webcc/soap_service.h"

class CalcService : public webcc::SoapService {
 public:
  bool Handle(const webcc::SoapRequest& soap_request,
              webcc::SoapResponse* soap_response) override;
};
```

The `Handle` method has two parameters, one for request (input), one for response (output).

The implementation is quite straightforward:

- Get operation (e.g., add) from request;
- Get parameters (e.g., x and y) from request;
- Calculate the result;
- Set namespaces, result name and so on to response;
- Set result to response.

```cpp
// calc_service.cpp

bool CalcService::Handle(const webcc::SoapRequest& soap_request,
                         webcc::SoapResponse* soap_response) {
  double x = 0.0;
  double y = 0.0;
  try {
    x = std::stod(soap_request.GetParameter("x"));
    y = std::stod(soap_request.GetParameter("y"));
  } catch (const std::exception&) {
    return false;
  }

  const std::string& operation = soap_request.operation();

  std::function<double(double, double)> calc;

  if (operation == "add") {
    calc = [](double x, double y) { return x + y; };

  } else if (operation == "subtract") {
    calc = [](double x, double y) { return x - y; };

  } else if (operation == "multiply") {
    calc = [](double x, double y) { return x * y; };

  } else if (operation == "divide") {
    calc = [](double x, double y) { return x / y; };

    if (y == 0.0) {
      return false;
    }
  } else {
    return false;
  }

  if (!calc) {
    return false;
  }

  double result = calc(x, y);

  soap_response->set_soapenv_ns(webcc::kSoapEnvNamespace);
  soap_response->set_service_ns({
    "cal",
    "http://www.example.com/calculator/"
  });

  soap_response->set_operation(soap_request.operation());

  soap_response->set_result_name("Result");
  soap_response->set_result_moved(std::to_string(result), false);

  return true;
}
```

The usage of `std::function<double(double, double)>` and lambda expressions hugely simplifies the implementation.

Next step, create a `SoapServer` and bind `CalcService` to it with a URL.

```cpp
int main(int argc, char* argv[]) {
  // Check argc and argv ...

  std::uint16_t port = static_cast<std::uint16_t>(std::atoi(argv[1]));
  std::size_t workers = 2;  // Number of worker threads

  try {
    webcc::SoapServer server(port, workers);

    server.Bind(std::make_shared<CalcService>(), "/calculator");
    server.Run();

  } catch (const std::exception& e) {
    std::cerr << "Exception: " << e.what() << std::endl;
    return 1;
  }

  return 0;
}
```

The server is created with a **port number** which will be listened on to **asynchronously** accept client connections. The connections will be firstly put into a **queue** and then processed by the **worker threads**. The number of worker threads is determined by the `workers` parameter.

When bind a service, the URL is what the clients will put in the HTTP request to access your service:
```plain
POST /calculator HTTP/1.1
```

Binding multiple services to a server is allowed, but the URL must be unique for each service.

To invoke the `add` operation of the calculator service, an example of the client HTTP request would be:
```plain
POST /calculator HTTP/1.1
Content-Type: text/xml; charset=utf-8
Content-Length: 263
Host: localhost:8080
SOAPAction: add

<?xml version="1.0"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
        <soap:Body>
                <ser:add xmlns:ser="http://www.example.com/calculator/">
                        <ser:x>1.000000</ser:x>
                        <ser:y>2.000000</ser:y>
                </ser:add>
        </soap:Body>
</soap:Envelope>
```

And the HTTP response is:
```plain
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: 262

<?xml version="1.0"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
        <soap:Body>
                <cal:addResponse xmlns:cal="http://www.example.com/calculator/">
                        <cal:Result>3.000000</cal:Result>
                </cal:addResponse>
        </soap:Body>
</soap:Envelope>
```

See the [full example](https://github.com/sprinfall/webcc/tree/master/examples/soap_calc_server.cc) for more details.
