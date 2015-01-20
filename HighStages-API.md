#HighStages provides the tools necessary to build a high-performance pipeline based system.

> This is VERY preliminary description of the API for using HighStages.

Each processing step in the pipeline is called a stage.  Each stage is implemented by a class derived directly or indirectly from a common base class, HighQueue::Stages::Stage.

## A brief overview of The Stage class.

The Stage class provides support for the Stage life-cycle which will be described in more detail below.   There are two methods that will be of most interest to a programmer developing a new Stage.

```            
   virtual void handle(Message & message) = 0;
   void send(Message & message);
```

### The handle() method.
Each stage needs to provide an implementation of the handle() method. This method is used to deliver a message to the stage. 

For most stages this method will perform all the stage-specific processing provided by this stage in this method, which of course can call other methods in this object, or can be attached to other objects as necessary to get the work done.  At some point in the processing the stage may have message(s) to send on down the pipeline.  It can do this by calling the send() method -- passing either the message it received via the handle() call, or a new message that was filled with data generated while handling the incoming message.

The send() method may be called as many times as necessary during the processing of a single input message, or for some input messages it may not be necessary call send() at all.  The actual work being done by the stage determines this.

Note that once a message is passed to the the send method, the contents of that message will no longer be available to the sending stage.  Instead the message object will point to an empty buffer suitable for building the next output message.  In particular pointers and references to the contents of the old message are invalidated by the send call.


##The life cycle of a Stage

During its lifetime, a typical stage will pass through a series of states. The framework will call methods to notifiy the stage of each of these states.  For most such calls no action is required.  The base class provides a default implementation for everything except the handle() method, so a stage implementation can ignore any state that is not relevant to it's purpose.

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
   * Start may still fail due to "runtime issues" (remote host denied connection, can't open file, etc.)
1: Handle
   * This is the workhorse method described above.
1. Pause (optional)
   * Temporarily stop sending to destination without releasing resources.
1. Resume
   * Continue after a pause
1. Stop
   * Begin the shut-down process.  Stop producing output.
     * Note: handle may be called after stop.  The stage should decide what action is appropriate, but it
       should never call send() after receiving a call to stop().
1. Finish
   * Final cleanup including joining threads, closing files and database connections, etc. 
1. Destruct     
   * There should be nothing left, but check just to be sure.

##Classes derived from Stage.


> END OF VERY PRELIMINARY DOCUMENTATION.  More is on the way.