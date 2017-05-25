Following are the stages of the life cycle −

**New** − A new thread begins its life cycle in the new state. It remains in this state until the program starts the thread. It is also referred to as a born thread.

**Runnable** − After a newly born thread is started, the thread becomes runnable. A thread in this state is considered to be executing its task.

**Waiting** − Sometimes, a thread transitions to the waiting state while the thread waits for another thread to perform a task. A thread transitions back to the runnable state only when another thread signals the waiting thread to continue executing.

**Timed Waiting** − A runnable thread can enter the timed waiting state for a specified interval of time. A thread in this state transitions back to the runnable state when that time interval expires or when the event it is waiting for occurs.

**Terminated (Dead)** − A runnable thread enters the terminated state when it completes its task or otherwise terminates.

**_<u>Thread Priorities<u>_**

Every Java thread has a priority that helps the operating system determine the order in which threads are scheduled.

Java thread priorities are in the range between MIN_PRIORITY (a constant of 1) and MAX_PRIORITY (a constant of 10). By default, every thread is given priority NORM_PRIORITY (a constant of 5).

Threads with higher priority are more important to a program and should be allocated processor time before lower-priority threads. However, thread priorities cannot guarantee the order in which threads execute and are very much platform dependent.

**_<u>Thread Methods<u>_**

**public void start()** - Starts the thread in a separate path of execution, then invokes the run() method on this Thread object.

**public void run()** - If this Thread object was instantiated using a separate Runnable target, the run() method is invoked on that Runnable object.

**public final void setName(String name)** - Changes the name of the Thread object. There is also a getName() method for retrieving the name.

**public final void setPriority(int priority)** - Sets the priority of this Thread object. The possible values are between 1 and 10.

**public final void setDaemon(boolean on)** - 

1. A parameter of true denotes this Thread as a daemon thread.

6. A daemon thread is a thread that does not prevent the JVM from exiting when the program finishes but the thread is still running.Daemon thread in java is a service provider thread that provides services to the user thread. Its life depend on the mercy of user threads i.e. when all the user threads dies, JVM terminates this thread automatically. There are many java daemon threads running automatically e.g. gc, finalizer etc.JVM doesn’t wait for any daemon thread to finish before exiting.


2. Any thread created by main thread, which runs main method in Java is by default non daemon because Thread inherits its daemon nature from the Thread which creates it i.e. parent Thread and since main thread is a non daemon thread, any other thread created from it will remain non-daemon until explicitly made daemon by calling setDaemon(true). 

3. Thread.setDaemon(true) makes a Thread daemon but it can only be called before starting Thread in Java. It will throw IllegalThreadStateException if corresponding Thread is already started and running.

4. Daemon Threads are suitable for doing background jobs like housekeeping, Though I have yet to use it for any practical purpose in application code. 

5. Example - DaemonThreadExample.java and CrunchifyDaemonThread.java


**public final synchronized void join(long millis) or public final void join() or public final synchronized void join(long millis, int nanos):** - 

1. The current thread invokes this method on a second thread, causing the current thread to block until the second thread terminates or the specified number of milliseconds passes. Join method allows you to serialize processing of two threads

1. Example : ThreadJoinExample.java and Join.java
	
**public void interrupt()** - 

1. Interrupts this thread, causing it to continue execution if it was blocked for any reason.

1. An interrupt is an indication to a thread that it should stop what it is doing and do something else. It's up to the programmer to decide exactly how a thread responds to an interrupt, but it is very common for the thread to terminate.

1. The interrupt mechanism is implemented using an internal flag known as the interrupt status. Invoking Thread.interrupt sets this flag. When a thread checks for an interrupt by invoking the static method Thread.interrupted, interrupt status is cleared. The non-static Thread.isInterrupted, which is used by one thread to query the interrupt status of another, does not change the interrupt status flag.

1. If any thread is in sleeping or waiting state (i.e. sleep() or wait() is invoked), calling the interrupt() method on the thread, breaks out the sleeping or waiting state throwing InterruptedException. If the thread is not in the sleeping or waiting state, calling the interrupt() method performs normal behaviour and doesn't interrupt the thread but sets the interrupt flag to true.

1. The isInterrupted() method returns the interrupted flag either true or false. The static interrupted() method returns the interrupted flag afterthat it sets the flag to false if it is true.

1. TestInterrupt.java

**public final boolean isAlive()** - Returns true if the thread is alive, which is any time after the thread has been started but before it runs to completion.

**public static void yield()** - 

1. Causes the currently running thread to yield to any other threads of the same priority that are waiting to be scheduled.

1. ThreadYield.java

**public static void sleep(long millisec)** - Causes the currently running thread to block for at least the specified number of milliseconds.

1. Sleep always pause the current thread execution.

1. The actual time thread sleeps before waking up and start execution depends on system timers and schedulers. 

1. Thread sleep doesn’t lose any monitors or locks current thread has acquired.

1. Any other thread can interrupt the current thread in sleep, in that case InterruptedException is thrown.

1. Thread.sleep() interacts with the thread scheduler to put the current thread in wait state for specified period of time. Once the wait time is over, thread state is changed to runnable state and wait for the CPU for further execution. So the actual time that current thread sleep depends on the thread scheduler that is part of operating system.

1. TestSleepWithLock.java

**public static boolean holdsLock(Object x)** - Returns true if the current thread holds the lock on the given Object. Example TestHoldsLock.java

**public static Thread currentThread()** - Returns a reference to the currently running thread, which is the thread that invokes this method.

**public static void dumpStack()** - Prints the stack trace for the currently running thread, which is useful when debugging a multithreaded application. Example TestHoldsLock.java

**_<u>Object Methods<u>_** Example WaitAndNotify.java, InterThreadCommunicationExample.java, NotifyAndNotifyAll.java

**void notify()**

1. Wakes up a single thread that is waiting on this object's monitor.

1. This method should only be called by a thread that is the owner of this object's monitor.

1. The awakened thread will not be able to proceed until the current thread relinquishes the lock on this object. 

1. Throws IllegalMonitorStateException --if the current thread is not the owner of this object's monitor.

**void notifyAll()**

1. Same as notify, but it wakes up all threads that are waiting on this object's monitor. 

**void wait()** 

1. Causes current thread to wait until another thread invokes the notify() method or the notifyAll() method for this object.

1. The current thread must own this object's monitor. The thread releases ownership of this monitor and waits until another thread notifies threads waiting on this object's monitor to wake up either through a call to the notify method or the notifyAll method. The thread then waits until it can re-obtain ownership of the monitor and resumes execution.

1. It will throw the following runtime exceptions:
     * IllegalMonitorStateException -- if the current thread is not the owner of the object's monitor.

     * InterruptedException -- if another thread has interrupted the current thread. The interrupted status of the current thread is cleared when this exception is thrown.

### Notes

**When to use yield()?**

I would say practically never. Its behaviour isn't standardly defined and there are generally better ways to perform the tasks that you might want to perform with yield():

if you're trying to use only a portion of the CPU, you can do this in a more controllable way by estimating how much CPU the thread has used in its last chunk of processing, then sleeping for some amount of time to compensate

if you're waiting for a process or resource to complete or become available, there are more efficient ways to accomplish this, such as by using join() to wait for another thread to complete, using the wait/notify mechanism to allow one thread to signal to another that a task is complete, or ideally by using one of the Java 5 concurrency constructs such as a Semaphore or blocking queue.


### Difference

1. **Yielding**: Literally, to 'yield' means to let go, to give up, to surrender. A yielding thread tells the operating system (or the virtual machine, or what not) it's willing to let other threads be scheduled in its stead. This indicates it's not doing something too critical. It's only a hint, though, and not guaranteed to have any effect.

1. **Joining**: When multiple threads 'join' on some handle, or token, or entity, all of them wait until all other relevant threads have completed execution (entirely or upto their own corresponding join). That means a bunch of threads have all completed their tasks. Then each one of these threads can be scheduled to continue other work, being able to assume all those tasks are indeed complete. (Not to be confused with SQL Joins!)

1. **Interruption**: Used by one thread to 'poke' another thread which is sleeping, or waiting, or joining - so that it is scheduled to continue running again, perhaps with an indication it has been interrupted. (Not to be confused with hardware interrupts!)

1. **Wait and Sleep**
      * Main difference between wait and sleep is that wait() method release the acquired monitor when thread is waiting while Thread.sleep() method keeps the lock or monitor even if thread is waiting.
      * Wait method in java should be called from synchronized method or block while there is no such requirement for sleep() method.
      * Another difference is Thread.sleep() method is a static method and applies on current thread, while wait() is an instance specific method and can get out of wait only if some other thread calls notify method on same object.
      * In case of sleep, sleeping thread immediately goes to Runnable state after waking up while in case of wait, waiting thread first acquires the lock and then goes into Runnable state.
      * if you require a specified second of pause use sleep() method or if you want to implement inter-thread communication use wait method.


1. **Produce & Consumer** Example - ProducerConsumerPattern.java, Producer.java, Consumer1.java and Consumer2.java.

     * The producer and the consumer, who share a common, fixed-size buffer used as a queue. The producer’s job is to generate a piece of data, put it into the buffer and start again. At the same time, the consumer is consuming the data (i.e., removing it from the buffer) one piece at a time. The problem is to make sure that the producer won’t try to add data into the buffer if it’s full and that the consumer won’t try to remove data from an empty buffer. Producer doesn't need to know about who is consumer or how many consumers are there. Same is true with Consumer. Producer and Consumer can work with different speed. There is no risk of Consumer consuming half-baked item. In fact by monitoring consumer speed one can introduce more consumer for better utilization. Separating producer and Consumer functionality result in more clean, readable and manageable code.

    * BlockingQueue interface from Java provides an easy way to handle Producer-Consumer problem.

1. Other examples - DeadLockDemo.java, DeadLockFixed.java, FairLock.java, Lock.java, TestRunnableThread.java, TestThread.java, ThreadLocalExample.java, ThreadLocalTest.java, WaitAndSleep.java

- **java.util.concurrent.atomic provides thread safety by using volatile instance variable and not by synchronizing.**
- 
