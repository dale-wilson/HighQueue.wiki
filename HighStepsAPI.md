#HighStages API

> This is VERY preliminary description of the API for using HighStages.  Do not trust it.  It *WILL* change.

HighStages provides the tools necessary to build a high-performance pipeline-based system.  In particular the actual work is done by objects called Stages.  

Messages are passed from one Stage to the next as they make their way through the pipeline.  Note that these are the same Messages used by HighQueue.  See the HighQueue API for more information the API provided by the Message object.

This document describes the API needed to define a Stage.

## A brief overview of The Stage class.

Each Stage is implemented by a class derived directly or indirectly from a common base class, `HighQueue::Stages::Stage`.

The Stage class provides support for the Stage life cycle.  This life cycle is described in more detail below.  

To get started developing a new Stage, though, there are only a few important methods.

```            
   virtual void handle(Message & message);
   virtual void run();
   void send(Message & message);
```
### The handle() method.

Stages that expect to receive messages from other Stages must provide an implementation of the handle() method. This method is called when the previous Stage wishes to deliver a message to this Stage.

The default implement ion of the Handle() method throws an exception indicating a Message was delivered to a Stage that was not expecting it.

For most Stages the handle() method will perform all the Stage-specific processing.  The handle() method may, of course, call on other methods and other objects to assist its work.

###The Send() method.

At some point in the processing the Stage may have message(s) to send down the pipeline to the following Stage.  It can do this by calling the send() method -- passing either the message it received via the handle() call, or a new message that was filled with data generated while handling the incoming message.

The send() method may be called as many times as necessary during the processing of a single input message.  For some input messages it may not be necessary call send() at all.  The actual work being done by the stage determines this.

Note that once a message is passed to the the send method, the contents of that message will no longer be available to the sending Stage.  Instead the message object will contain an empty buffer suitable for building the next output message.  In particular pointers and references to the contents of the old message are invalidated by the send call.

> Note: It is perfectly acceptable to have a Stage that never calls send() -- the pipeline has to end somewhere.  However, Stages that never call send should check in the validation() step of the Stage life cycle to be sure that no destination (following Stage) was attached in order to detect configuration errors.


### Alternatives to Handle: boost asio handle or the run() method.

Some Stages do not handle incoming Messages, but actually generate Messages from other sources.  Examples include a Stage that reads incoming messages from a socket, or a Stage that monitoreds a hardware device and generates messages when a significant state change occurs.

For the Stages that read data from a socket, the suggested approach is to use boost::asio.   HighStages includes a support class, AsioService to facilitate using asio.   Since the AsioService has its own thread pool and monitors sockets and other asynchronous sources of data, the Stage can use the asio handle() callback methods to trigger sending messages.   Care should be take ensure that the downstream stages are called in a single thread (at a time).  The asio strand support can provide this, or each Asio based Stage can simply only have one outstanding request at a time.

For the cases in which Asio is not suitable, HighStages also includes support for starting a separate thread to service a stage.  Stages which need this capability should implement the virtual run() method.  The run() method is executed in a Stage-specific thread.  It should contain a loop that continues to generate messages until the stopping_ flag in the Stage base class is set.

##The life cycle of a Stage

During its lifetime, a typical Stage will pass through a series of states. The framework will call methods to notify the Stage of each of these states.  For most such calls no action is required and the Stage should not override the notification method. The base class provides a default implementation for everything except the handle() method.  A Stage implementation can ignore any state that is not relevant to it's purpose.

###Stage Life Cycle
1. Construct 
   * Provide a null constructor for use during production.  
      * Other constructors may be present for testing purposes.
1. Configure
   * Capture parameters from a configuration object.
1. Attach[Resource type]     
   * Attach destination(s) and other resources as needed.
1. Validate
   * Check configuration and attachments to identify problems before the system goes into execution.
1. Start
   * Go live (open files, sockets, start threads, establish database connections, etc.)
   * Start should not fail due to bad configuration or attachments. 
     * Problems should have been identified in the validate step.
   * Start may still fail due to runtime issues (i.e.: remote host denied connection, can't open file, etc.)
1. Handle
   * This is the workhorse method described above.
1. Pause (optional)
   * Temporarily stop sending to destination without releasing resources.
1. Resume
   * Continue after a pause
1. Stop
   * Begin the shut-down process.  Stop producing output.
     * Note: The handle() method may be called after stop is called.  
       The Stage should decide what action is appropriate, but it
       should never call send() after receiving a call to stop().
1. Finish
   * Final cleanup including joining threads, closing files and database connections, etc. 
1. Destruct     
   * There should be nothing left, but check just to be sure.

##Classes derived from Stage.

####StageToMessage

It is extremely common for a Stage to send an output message to the next Stage in the pipeline.   This base class creates and allocates a Message (named outMessage_) for use by the handle() implementation, and checks to be sure a destination (following Stage) has been attached.

####ThreadedStageToMessage

Normally Stages run in the thread used to call the handle() method. Some Stages do not receive incoming Messages, but instead generate Message based on some external source.  These Stages may need a processing thread to perform the Message generation. This class creates a processing thread in response to the start() life cycle call.  It also requests that the thread stop in response to the stop() life cycle call, and actually joins the thread (waits for it to exit) and the finish() life cycle call.

Stages derived from ThreadedStageToMessage must implement the pure virtual method named run() to do the work of the Stage.

> END OF VERY PRELIMINARY DOCUMENTATION.  More is on the way.