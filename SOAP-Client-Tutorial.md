Firstly, please install [SoapUI Open Source](https://www.soapui.org/downloads/latest-release.html) if you don't have it. It's not mandatory, but it helps a lot to generate sample requests. Otherwise, you have to read the WSDL files manually to figure out what the APIs look like.

Take the calculator web service provided by ParaSoft as an example. Download the WSDL from http://ws1.parasoft.com/glue/calculator.wsdl, create a SOAP project within SoapUI (remember to check "**Create sample requests for all operations?**"), you will see the sample request for "add" operation as below:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:cal="http://www.parasoft.com/wsdl/calculator/">
<soapenv:Header/>
<soapenv:Body>
   <cal:add>
      <cal:x>1</cal:x>
      <cal:y>2</cal:y>
   </cal:add>
</soapenv:Body>
</soapenv:Envelope>
```

In order to call the "add" operation, we have to send a HTTP request with the above SOAP envelope as the content. Let's see how to do this with *webcc*.

Firstly, create a class `CalcClient` with a `webcc::SoapClient` member variable:

```cpp
#include "webcc/soap_client.h"

class CalcClient {
 public:
  CalcClient(const std::string& host, const std::string& port) {
  }

 private:
  webcc::SoapClient soap_client_;
};
```

Initialize the URL, host, port and so on in the constructor:
```cpp
class CalcClient {
 public:
  CalcClient(const std::string& host, const std::string& port)
      : soap_client_(host, port) {
    soap_client_.set_url("/glue/calculator");
    soap_client_.set_service_ns({
      "cal", "http://www.parasoft.com/wsdl/calculator/"
    });
    soap_client_.set_result_name("Result");
  }
```
 
Because four calculator operations (*add*, *subtract*, *multiply* and *divide*) all have two parameters, we create a wrapper for `SoapClient::Call()`, name is as `Calc`:
```cpp
 private:
  bool Calc(const std::string& operation,
            const std::string& x_name, const std::string& y_name,
            double x, double y,
            double* result) {
    std::vector<webcc::SoapParameter> parameters{
      { x_name, x },
      { y_name, y }
    };

    std::string result_str;
    if (!soap_client_.Request(operation, std::move(parameters), &result_str)) {
      PrintError();
      return false;
    }

    try {
      *result = std::stod(result_str);
    } catch (const std::exception&) {
      return false;
    }

    return true;
  }
```

Note that the local parameters are moved (with `std::move()`). This is to avoid expensive copy of long string parameters, e.g., XML strings.

Finally, we implement the four operations simply as the following:
```cpp
 public:
  bool Add(double x, double y, double* result) {
    return Calc("add", "x", "y", x, y, result);
  }

  bool Subtract(double x, double y, double* result) {
    return Calc("subtract", "x", "y", x, y, result);
  }

  bool Multiply(double x, double y, double* result) {
    return Calc("multiply", "x", "y", x, y, result);
  }

  bool Divide(double x, double y, double* result) {
    return Calc("divide", "numerator", "denominator", x, y, result);
  }
```

With this `CalcClient`, you can then call the web services easily:
```cpp
int main() {
  CalcClient calc("ws1.parasoft.com", "");  // Use default port 80

  double result = 0.0;
  if (calc.Add(1.0, 2.0, &result)) {
    printf("add: %.1f\n", result);
  }

  // ...
}
```

See the [full example](https://github.com/sprinfall/webcc/tree/master/examples/soap_calc_client_parasoft.cpp) for more details.
