# Conditions
* EBCpp setup is done and the ebevents are working
* Installed OpenSSL 
* Some know how to create certificates
* define **EB_OPENSSL** in ebconfig.h

# Compiler / Linker Setup
 		For Linux
	 		add "-I/{OPENSSL_PATH}/include" to Compiler
 			add "-lssl -lcrypto" to Linker
 			add "-L/{OPENSSL_PATH}/lib" to Linker

 		For Windows
 			add "-I/{OPENSSL_PATH}/include" to Compiler
 			add "-lssl -lcrypto" to linker
 			add "-L/{OPENSSL_PATH}/lib" to Linker
 			copy "{OPENSSL_PATH}/bin/libssl-1_1-*.dll" to output directory (exe path)
 			copy "{OPENSSL_PATH}/bin/libcrypto-1_1-*.dll" to output directory (exe path)

# Setup the HTTPS Server
```c++
#include "../../src/ebeventloop.h"
#include "../../src/http/ebhttpsserver.h"

class HTTPSTest
{
public:
	HTTPSTest() : server()
	{
		server.newRequest.connect(std::bind(&HTTPSTest::newRequest, this, std::placeholders::_1 ));
		server.bind(44544);
	}

	~HTTPSTest()
	{

	}

private:

	void newRequest( std::shared_ptr<EBCpp::EBHTTPRequest> request )
	{
		request->sendReply("<html><head></head><body>Hello World!</body></html>");
	}

	EBCpp::EBHTTPSServer server;
};

int main()
{
	try
	{
		HTTPSTest tt;
		return EBCpp::EBEventLoop::getMainLoop().exec();
	}
	catch( std::exception & ex )
	{
		std::cout << "EXCEPTION " << ex.what() << std::endl;
	}
	return 0;
}
```
