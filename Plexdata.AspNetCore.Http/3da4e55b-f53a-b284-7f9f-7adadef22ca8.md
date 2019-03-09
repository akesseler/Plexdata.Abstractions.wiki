# IHttpResponseFacade Methods
 

The <a href="d975ae9c-5e97-694d-0179-7d3fa375f4f6">IHttpResponseFacade</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ae184d56-08a1-bb12-d1a1-e7d0d187a8ca">OnCompleted(Func(Task))</a></td><td>
Adds a delegate to be invoked after the response has finished being sent to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="0b9d4fa2-3ed5-c558-1530-e3ecbed4c25d">OnCompleted(Func(Object, Task), Object)</a></td><td>
Adds a delegate to be invoked after the response has finished being sent to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f0d46c7e-be82-1dcf-0e04-4b03fd6571b3">OnStarting(Func(Task))</a></td><td>
Adds a delegate to be invoked just before response headers will be sent to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4832569c-1281-5128-5459-cd47f8553b6c">OnStarting(Func(Object, Task), Object)</a></td><td>
Adds a delegate to be invoked just before response headers will be sent to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="52ab4ed0-3738-d59d-9e2d-538f82ada12f">Redirect(String)</a></td><td>
Returns a temporary redirect response (HTTP 302) to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="822a2d59-d1a6-da13-87e8-52187a0d988e">Redirect(String, Boolean)</a></td><td>
Returns a redirect response (HTTP 301 or HTTP 302) to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ced50947-e2a3-297e-e57e-e6a64e54f546">RegisterForDispose</a></td><td>
Registers an object for disposal by the host once the request has finished processing.</td></tr></table>&nbsp;
<a href="#ihttpresponsefacade-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="b06f9dc0-8376-95c7-42b4-ac290d5ad8c8">ToInstance</a></td><td>
Converts an instance of interface <a href="d975ae9c-5e97-694d-0179-7d3fa375f4f6">IHttpResponseFacade</a> into its instance of class HttpResponse.
 (Defined by <a href="a5e47e58-88be-62e3-08af-354d71a50439">ContextExtension</a>.)</td></tr></table>&nbsp;
<a href="#ihttpresponsefacade-methods">Back to Top</a>

## See Also


#### Reference
<a href="d975ae9c-5e97-694d-0179-7d3fa375f4f6">IHttpResponseFacade Interface</a><br /><a href="c1f9dc86-9234-0871-c7d9-8a69a8b9c930">Plexdata.AspNetCore.Http.Abstraction Namespace</a><br />