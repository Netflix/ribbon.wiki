The following APIs are available in RibbonRequest:

<pre><code>T execute()</code></pre>
 Blocking API that returns a single (or last element if there is a sequence of objects from the execution) element

***

<pre><code>Future<T> queue()</code></pre> 
Non blocking API that returns a Future, where its get() method is blocking and returns a single (or last element if there is a sequence of objects from the execution) element

***

<pre><code>Observable<T> observe()</code></pre>
Non blocking API that returns an [Observable](https://github.com/Netflix/RxJava/wiki/Observable) while the execution is started asynchronously

***

<pre><code>Observable<T> toObservable()</code></pre>
Non blocking API that returns an [Observable](https://github.com/Netflix/RxJava/wiki/Observable). The execution is not started until the returned Observable is subscribed to.

***

<pre><code>RequestWithMetaData<T> withMetadata()</code></pre> 
Create a decorated `RequestWithMetaData` where you can call its similar blocking or non blocking APIs to get `RibbonResponse`, which in turn contains returned object(s) and some meta data from Hystrix execution.


