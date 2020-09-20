# Conditions
* EBCpp setup is done and the ebevents are working

# Setup the HTTP Server
```c++
#include "../../src/ebeventloop.h"
#include "../../src/http/ebplainhttpserver.h"

class HTTPTest
{
public:
	HTTPTest() : server()
	{
		server.newRequest.connect(std::bind(&HTTPSTest::newRequest, this, std::placeholders::_1 ));
		server.bind(44544);
	}

	~HTTPTest()
	{

	}

private:

	void newRequest( std::shared_ptr<EBCpp::EBHTTPRequest> request )
	{
		request->sendReply("<html><head></head><body>Hello World!</body></html>");
	}

	EBCpp::EBPlainHTTPServer server;
};

int main()
{
	try
	{
		HTTPTest tt;
		return EBCpp::EBEventLoop::getMainLoop().exec();
	}
	catch( std::exception & ex )
	{
		std::cout << "EXCEPTION " << ex.what() << std::endl;
	}
	return 0;
}
```
