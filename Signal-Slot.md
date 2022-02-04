The EBCpp framework is based on a signal-slot-system. The signal-slot-concept is a well known concept for programmers. This page will cover the implementation from this framework. 

Each EBCpp Object may have events (signals) that can be send to receivers (slots). For easier usage of the signal slot system makros are defined. An event sender instance allways life in a `EBObject` instance. It is deleted and disconnected if the EBObject instace is deleted. Events should be public for an easy usage within other classes. Multiple slots can be connected with a single event. 

If an event is send (emitted), the event parameters are copied to an `EBEventLoop` that will handle this events in its event loop thread. Emitting events is thread safe. If the object, that has emitted the event, is deleted before the event is handled, the event is deleted and will not be handled any more. For an easier usage (single event loop programms) a main event loop is defined by the `EBEventLoop` class. This event loop should be called by the main funcion, after initializing all needed object instances. 

The following example will show how a signal slot connection is created an used by the EBTimer. The EBTimer class is an class that emittes an event after a specific time. In this example the event is emitted afer 1000 ms (1 s). First of all a class `Example` is defined and inherited from the `EBObject` class. Now this class is able to receive and send events through an event loop. In the constructor the connection to the timeout event of the `EBTimer` is created. The timer is started with an repeating 1 s timeout so that the `timeout` slot is called if the time is over. After the slot is called for 5 times the application is closed. 


```C++

#include <EBObject.hpp>
#include <EBTimer.hpp>

// Example class that is inherited from the EBObject class
class Example : public EBCpp::EBObject<Example>
{
public:
    // Constructor that creates the connection from the timer timeout to the timeout slot of the Example class.
    Example() : timeoutCounter(0)
    {
        // Connect the signal (timeout) with the lot Example::timeout
        timer.timeout.connect(this, &Example::timeout);

        // Start the timer with an 1 s repeating timeout.
        timer.start(100);
    }

private:

    // The timer instance
    EBCpp::EBTimer timer;

    int timeoutCounter;

    // The slot that is called by the timer
    EB_SLOT(timeout)
    {
        std::cout << "Timeout " << timeoutCounter++ << "!" << std::endl;

        // Exit after 5 timeouts
        if( timeoutCounter == 5 )
        {
            EBCpp::EBEventLoop::getInstance()->exit();
        }
    }

};

int main()
{
    // Create an instance of the example class
    Example example;

    // Execute the main event loop
    EBCpp::EBEventLoop::getInstance()->exec();

    return 0;
}
```

