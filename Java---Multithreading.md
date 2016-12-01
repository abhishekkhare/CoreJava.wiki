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
	
**public void interrupt()** - Interrupts this thread, causing it to continue execution if it was blocked for any reason.

**public final boolean isAlive()** - Returns true if the thread is alive, which is any time after the thread has been started but before it runs to completion.

**public static void yield()** - 
1. Causes the currently running thread to yield to any other threads of the same priority that are waiting to be scheduled.

1. 

**public static void sleep(long millisec)** - Causes the currently running thread to block for at least the specified number of milliseconds.

**public static boolean holdsLock(Object x)** - Returns true if the current thread holds the lock on the given Object.

**public static Thread currentThread()** - Returns a reference to the currently running thread, which is the thread that invokes this method.

**public static void dumpStack()** - Prints the stack trace for the currently running thread, which is useful when debugging a multithreaded application.


### Notes

**When to use yield()?**

I would say practically never. Its behaviour isn't standardly defined and there are generally better ways to perform the tasks that you might want to perform with yield():

if you're trying to use only a portion of the CPU, you can do this in a more controllable way by estimating how much CPU the thread has used in its last chunk of processing, then sleeping for some amount of time to compensate

if you're waiting for a process or resource to complete or become available, there are more efficient ways to accomplish this, such as by using join() to wait for another thread to complete, using the wait/notify mechanism to allow one thread to signal to another that a task is complete, or ideally by using one of the Java 5 concurrency constructs such as a Semaphore or blocking queue.
