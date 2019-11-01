CompletionStage & CompletableFuture
---------------------------------------------------------------------------------------------
Introduced in Java 1.8

try / catch will not work with threads whice catching exceptions ! ( need to understand this in detail ) 

'Task' >> 	something that a computer has to do 
			it may take an input and may produce an output 


different ways of starting concurrent work :

#1 using Runnable 
Runnable runnable = () -> {
	//do something 
};

#2 using Callable interface - it can produce result and fail with a checked exception 
Callable<User> readUser = () -> {
	//do something 
};

Patterns to start tasks async :
Pattern #1 Runnable Pattern 
Thread t = new Thread();
t.start(new Runnable());

This pattern should NOT BE USED 

Pattern#2 Executor Pattern 
Runnable task = () -> {
	//do something 
};

/** this is just one of many ways Factory methods **/
ExecutorService service = Executors.newSingleThreadExecutor();

/** pass the runnable **/
service.submit(task);

NOTE - you can also send Callable rather than runnable to ExecutorService.submit

The 'submit' will return a 'Future' object 

Future<String> future = service.submit(task);

There is not much we can do with the 'Future' object here .
At the most you can query it for the return object and you can cancel the task .
so all we can do is launch some task in another thread 
Thats it - that is all we can do in this case .

---------------------------------------------------------------------------------------------------
How do we go from 'Future' to 'CompletableFuture' ?
Ex:
Runnable task = () -> {
	//do something 
};
CompletableFuture<Void> completableFuture = CompletableFuture.runAsync(task );

Since our Task does not return anything our CF is of type 'void'

This is the first pattern 
NOTE >> CF does not work with 'Callable' but it does with 'Supplier' !!!

Ex: 
Supplier <String> task = () -> {
	return "abc";
};
CompletableFuture<String> completableFuture = CompletableFuture.supplyAsync(task );

Here we will be returning a value as string 

NOTE :
If the Task does not throw any checked exception ONLY then can you replace Callable with Supplier while sending to CF - why ?
since Supplier does NOT throw checked exception .

So till now we saw two patterns :
Pattern#1 CompletableFuture.runAsync which takes Runnable 
Pattern#2 CF.supplyAsync which takes Supplier 


---------------------------------------------------------------------------------------------------------------------
'Common Fork Join Pool' introduced with Java 8 

using CF to run tasks - these tasks are run in the 'Common Fork Join Pool' 
It is an extension of the Executor Service .

Ex1:
Runnable task = () -> { 	//do something  };
ExecutorService service = Executors.newSingleThreadExecutor();
Future <?> future = service.submit(task);

OR 
ExecutorService service = Executors.newSingleThreadExecutor();
CompletableFuture<Void> completableFuture = CompletableFuture.runAsync(task,service );

In above both types are one and the same .

---------------------------------------------------------------------------------------------------------------------
CF is a Java class that implements 2 interfaces :
	CompletionStage and Future 

	CompletionStage allows chaining 
	
	NOTE : IN CF a task has a state which is not the case with Executor or Future 
---------------------------------------------------------------------------------------------------------------------
5 methods in Future :

2 methods to get results - ( both are blocking )
get 
get(timeout ) >> once timeout is runout - it will raise an exception 

cancel >> to cancel execution of the task 

isDone >> is the task done 

isCancelled >> has the cancel method been called 
---------------------------------------------------------------------------------------------------------------------
Completable Future brings 5 unique methods :
join >> does not throw checked exception . same as 'getNow' 

getNow(T valueIfAbsent) >> checks if the task is done . if not done will cancel the task and return the parameter passed 'valueIfAbsent'

complete 		>> force the return of value 
obtrudeValue 	>> force the return of value 

completeExceptionally 	>> force an exception 
obtrudeException 		>> force an exception 
---------------------------------------------------------------------------------------------------------------------
How does 'complete'  work ?
checks if the task is done or not 
if done does nothing 
if not done - then it completes the task by interuppting the current process
---------------------------------------------------------------------------------------------------------------------
How does 'obtrudeValue'  work ?
works almost the same as 'complete'
checks if the task is done or not 
if done forces the return value to the value passed as parameter 
if not done - then it completes the task by interuppting the current process and sets the return value to the value passed as parameter.

---------------------------------------------------------------------------------------------------------------------
completeExceptionally forces completion 
obtrudeException forces completion even if the task is completed normally .
---------------------------------------------------------------------------------------------------------------------
IMP NOTES :
CF launch happens in 'Common Fork Join Pool '
this pool is made up of 'Daemon threads '
Daemon threads do NOT prevent JVM from exiting .
The only 'non daemon' thread that we have is the 'main' thread and it exited before CF initiated daemon thread could complete !!!
as a result we may not see any result .

Ex:
public static void main(String args[]){

	Runnable task () = -> {SOP};
	CompletableFuture<Void> completableFuture = CompletableFuture.runAsync(task);
}

To make sure that the CF started 'daemon' thread is allowed to complete lets make the 'main' thread sleep 

Ex:
public static void main(String args[]){

	Runnable task () = -> {SOP};
	CompletableFuture<Void> completableFuture = CompletableFuture.runAsync(task);
	
	Thread.sleep(100);
}
---------------------------------------------------------------------------------------------------------------------
Executor Service needs to be shutdown ! .... why ?

Ex :
public static void main(String args[]){
	
	ExecutorService service = Executors.newSingleThreadExecutor();
	
	Runnable task () = -> {SOP};
	CompletableFuture<Void> completableFuture = CompletableFuture.runAsync(task,executor);
	
	Thread.sleep(100);
}

when the above code is run the JVM does not exit and shutdown - why ?
Because though the main thread completed we had started the ExecutorService which is still running.

Ex: ( introduced ES shutdown ) 
public static void main(String args[]){
	
	ExecutorService service = Executors.newSingleThreadExecutor();
	
	Runnable task () = -> {SOP};
	CompletableFuture<Void> completableFuture = CompletableFuture.runAsync(task,executor);
	
	Thread.sleep(100);
	service.shutdown();
}

Now the JVM exits so thts could mean that ES is also a 'main' thread ?

Now if we are suspecting that ES starts a 'non daemon' thread is the 'sleep' required ?
lets try it out by removing sleep :
Ex: ( introduced ES shutdown ) 
public static void main(String args[]){
	
	ExecutorService service = Executors.newSingleThreadExecutor();
	
	Runnable task () = -> {SOP};
	CompletableFuture<Void> completableFuture = CompletableFuture.runAsync(task,executor);
		
	service.shutdown();
}

Even now the SOP is printed - this all points to the string possibility that ES is a 'non daemon' thread 
shutdown method runs all the tasks that are submitted .
---------------------------------------------------------------------------------------------------------------------
Examples using Supplier :


---------------------------------------------------------------------------------------------------------------------
Chapter 4 
	chaining tasks 
---------------------------------------------------------------------------------------------------------------------
Pipeline of tasks 
we have a list of primary keys , we need to get the user objects from db for given PK , then store them into a List 

first step is mapping PK to User object 
second step is reduction - aggregating all the objects into a List 

since first task produces an O/p it is bound to be a 'Supplier' - ( to get list of PK  )

Second task needs a model is to be done after the first task is done
	second task needs to be done AFTER first task 
	second task should be able to get value for supplied Key ( get User details )  - so this is a job of java.util.Function 
	Function takes given value and returns a specific object 
	
Ex: 

	
---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------	


Aynschronous Processing :
---------------------------------------------------------------------------------------------
'DeferredResult' is a Spring provided class that helps in long running tasks.
Rather than blocking for the task to complete - we can send an immediate response .
In the background the task continues till we get a response OR time out.
---------------------------------------------------------------------------------------------
'DeferredResult' provides 3 types of call backs :
	Completion
	Timeout
	Error 
---------------------------------------------------------------------------------------------
Your controller is eventually a function executed by the servlet container ( Tomcat) worker thread. 
Your service flow start with Tomcat and ends with Tomcat. 
Tomcat gets the request from the client, holds the connection, and eventually returns a response to the client. 
Your code (controller or servlet) is somewhere in the middle.

Consider this flow:
Tomcat get client request >> Tomcat executes your controller >> Release Tomcat thread but keep the client connection (don't return response) and run heavy processing on different thread >> When your heavy processing complete, update Tomcat with its response and return it to the client (by Tomcat).

Because the servlet (your code) and the servlet container (Tomcat) are different entities, then to allow this flow (releasing tomcat thread but keep the client connection) we need to have this support in their contract, the package javax.servlet, which introduced in Servlet 3.0 . 
Spring MVC use the new Servlet 3.0 capability when the return value of the controller is DeferredResult or Callable:
although they are two different things. 
Callable is an interface that is part of java.util, and it is an improvement for the Runnable interface (should be implemented by any class whose instances are intended to be executed by a thread). 
Callable allows to return a value, while Runnable does not. 
DeferredResult is a class designed by Spring to allow more options (that I will describe) for asynchronous request processing in Spring MVC, and this class just holds the result (as implied by its name) while your Callable implementation holds the async code. 
So it means you can use both in your controller, run your async code with Callable and set the result in DeferredResult, which will be the controller return value. 
So what do you get by using DeferredResult as the return value instead of Callable? DeferredResult has built-in callbacks like onError, onTimeout, and onCompletion. 
It makes error handling very easy.
In addition, as it is just the result container, you can choose any thread (or thread pool) to run on your async code. 
With Callable, you don't have this choice.

Regarding @Async, it is much more simple – annotating a method of a bean with @Async will make it execute in a separate thread. By default (can be overridden), Spring uses a SimpleAsyncTaskExecutor to actually run these methods asynchronously.

In conclusion, if you want to release Tomcat thread and keep the connection with the client while you do heavy processing, then your controller should return Callable or DeferredResult. Otherwise, you can run the code on method annotated with @Async
---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

------------------------------------------------------	---------------------------------------
How to increase the timeout value of DeferredResult and how to externalize it ?

This can be done by setting a property for spring boot in application.properties ( in milliseconds )
The property to be set is :
spring.mvc.async.request-timeout=xyz

---------------------------------------------------------------------------------------------
How to stop a thread ?
this is tricky .
The thread class has a method >> 'stop' 
this method should NOT be used at all !!! :)
This method was wrongly introduced in Java 1 - however since it was published - removing it 
would cause backward incompatibility issues.
Point is stay away from it 
---------------------------------------------------------------------------------------------
So what is the right way to STOP a thread ?
The best way is to call 'interrupt' on the running thread.
---------------------------------------------------------------------------------------------
How does 'Callable' differ from 'Runnable' ?
Both are used in aynchronous programming.
Callable allows to RETURN a value.
Runnable does NOT .
---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------
Tricks :
Thread.currentThread().getName() >> this will give the name of the currently running thread 
---------------------------------------------------------------------------------------------
Things to learn :
Fork join pool 
DeferredResult ( spring ) 
---------------------------------------------------------------------------------------------
References :
DeferredResult example : https://www.baeldung.com/spring-deferred-result

@Async Vs DefferedResult : https://stackoverflow.com/questions/17855852/difference-between-spring-mvcs-async-deferredresult-and-callable

DeferredResult timeoit : https://stackoverflow.com/questions/51006913/increasing-connection-timeout-for-tomcat-in-spring-boot

---------------------------------------------------------------------------------------------
spring and asynchronous programming
-----------------------------------------
Problem statement:
I've a long-running task defined in a Spring service. 
It is started by a Spring MVC controller. 
I want to start the service and return back an HttpResponse to the caller before the service ends. 
The service saves a file on file system at end. In javascript I've created a polling job to check servi	ce status.

In Spring 3.2 I've found the @Async annotation, but I don't understand how it is different from DeferredResult and Callable ?
When do I have to use @Async and when should I use DeferredResult?
-------------------------------------------------------------------------------------------------------------------------------
Explanation:
Your controller is eventually a function executed by the servlet container (I will assume it is Tomcat) worker thread. 
Your service flow start with Tomcat and ends with Tomcat. 
Tomcat gets the request from the client, holds the connection, and eventually returns a response to the client. 
Your code (controller or servlet) is somewhere in the middle.

Consider this flow:

Tomcat gets client request.
Tomcat executes your controller.
Release Tomcat thread but keep the client connection (don't return response) and run heavy processing on different thread.
When your heavy processing complete, update Tomcat with its response and return it to the client (by Tomcat).

Because the servlet (your code) and the servlet container (Tomcat) are different entities, then to allow this flow (releasing tomcat thread but keep the client connection) we need to have this support in their contract, the package javax.servlet, which introduced in Servlet 3.0 . 

DeferredResult takes advantage of the Servlet 3.0 AsyncContext. 
It will not block the thread like the others will when you need a result returned.
Another big benefit is that DeferredResult supports callbacks

 
DeferredResult is a class designed by Spring to allow more options (that I will describe) for asynchronous request processing in Spring MVC, and this class just holds the result (as implied by its name) while your Callable implementation holds the async code. 
So it means you can use both in your controller, run your async code with Callable and set the result in DeferredResult, which will be the controller return value. So what do you get by using DeferredResult as the return value instead of Callable? 

DeferredResult has built-in callbacks like onError, onTimeout, and onCompletion. 
It makes error handling very easy.
In addition, as it is just the result container, you can choose any thread (or thread pool) to run on your async code. 

Regarding @Async, it is much more simple – annotating a method of a bean with @Async will make it execute in a separate thread. 

In conclusion, if you want to release Tomcat thread and keep the connection with the client while you do heavy processing, then your controller should return Callable or DeferredResult. 
Otherwise, you can run the code on method annotated with @Asyn

























---------------------------------------------------------------------------------------------------------------------------------------------------------
References:
https://stackoverflow.com/questions/17855852/difference-between-spring-mvcs-async-deferredresult-and-callable

If you create threads uncontrollably, you may run out of these resources quickly.

The Thread Pool pattern helps to save resources in a multithreaded application, 
and also to contain the parallelism in certain predefined limits.

Thread Pool reuses threads for executing these tasks.

The Thread Pool pattern allows you to control the number of threads the application is creating.

'Executors' class is a factory that provides us with ThreadPools.

ThreadPoolExecutor:
The ThreadPoolExecutor is an extensible thread pool implementation with lots of parameters and hooks for fine-tuning.

The main configuration parameters that we’ll discuss here are: corePoolSize, maximumPoolSize, and keepAliveTime.


The corePoolSize parameter is the amount of core threads which will be instantiated and kept in the pool. 
If all core threads are busy and more tasks are submitted, then the pool is allowed to grow up to a maximumPoolSize.

The keepAliveTime parameter is the interval of time for which the 'extra' threads (i.e. threads that are instantiated in excess of the corePoolSize) are allowed to exist in the idle state.

So how do we get a 'ThreadPoolExecutor' ?

Looks like this is pretty standard code !
Create a 'FixedThreadPool' using 'Executors' factory methods and then simply cast it - thats it.
ThreadPoolExecutor executor =   (ThreadPoolExecutor) Executors.newFixedThreadPool(2);

Executors.newCachedThreadPool() 
corePoolSize is  set to 0, 
maximumPoolSize is set to Integer.MAX_VALUE 
keepAliveTime is 60 seconds for this one.

the cached thread pool may grow without bounds to accommodate any amount of submitted tasks.