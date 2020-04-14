Suppose you want to invoke a series of Actors as part of the implementation of an HttpGet request.  This means you need an async "request/response" pattern.  Presumably you have some data type representing the request, call it `TRequest` and some data type representing the response, call it `TResponse`.  Then to use Coyote in this situation you can use a TaskCompletionSource to wait for your actors to produce that `TResponse`.  While mixing TaskCompletionSource and Actors is not technically supported, this one "external" use of TaskCompletionSource does work.

The following implementation shows how you can use a generic `RequestResponseActor<TRequest, TResult>` actor to manage this.  An ExampleHttpServer shows how to use it, calling into your normal Coyote Actors (in this case a PingPongServer)  and then it finishes with an async [HttpGet] DoSomething method shows how to put it all together.

Some implementation notes follow this example below:

```c#
using System;
using Microsoft.Coyote;
using Microsoft.Coyote.Actors;
using Microsoft.Coyote.Specifications;
using Microsoft.Coyote.SystematicTesting;
using Microsoft.Coyote.Tasks;

namespace CoyoteTest
{
    public class RequestEvent<TRequest, TResult> : Event
    {
        public TRequest Request;
        public Microsoft.Coyote.Tasks.TaskCompletionSource<TResult> Completed = TaskCompletionSource.Create<TResult>();

        public RequestEvent(TRequest request)
        {
            this.Request = request;
        }
    }

    public class RequestResponseActor<TRequest, TResult> : Actor
    {
        private RequestEvent<TRequest, TResult> Request;

        protected override System.Threading.Tasks.Task OnInitializeAsync(Event initialEvent)
        {
            if (initialEvent is RequestEvent<TRequest, TResult> req)
            {
                this.Request = req;
                ProcessRequest(req.Request);
            }
            return base.OnInitializeAsync(initialEvent);
        }

        protected virtual void ProcessRequest(TRequest request)
        {
            throw new NotImplementedException();
        }


        protected void FinishRequest(TResult response)
        {
            this.Request.Completed.SetResult(response);
        }
    }

    [OnEventDoAction(typeof(PingEvent), nameof(HandlePing))]
    public class PingPongServer : Actor
    {
        public class PingEvent : Event
        {
            public string Message;
            public ActorId Caller;
        }
        public class PongEvent : Event
        {
            public string Message;
        }

        private void HandlePing(Event e)
        {
            if (e is PingEvent p)
            {
                this.SendEvent(p.Caller, new PongEvent() { Message = "Received: " + p.Message });
            }
        }

    }

    [OnEventDoAction(typeof(PingPongServer.PongEvent), nameof(HandlePong))]
    public class ExampleHttpServer : RequestResponseActor<string, string>
    {
        protected override void ProcessRequest(string request)
        {
            var id = this.CreateActor(typeof(PingPongServer));
            this.SendEvent(id, new PingPongServer.PingEvent() { Caller = this.Id, Message = request });
        }

        public void HandlePong(Event e)
        {
            string msg = ((PingPongServer.PongEvent)e).Message;
            this.FinishRequest(msg);
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            IActorRuntime runtime = RuntimeFactory.Create();

            Execute(runtime);

            Console.ReadLine();
        }

        [Test]
        public static async Microsoft.Coyote.Tasks.Task Execute(IActorRuntime runtime)
        {
            MyController controller = new MyController(runtime);
            await controller.DoSomething("Hello world!");
        }
    }

    class MyController
    {
        IActorRuntime runtime;

        public MyController(IActorRuntime runtime)
        {
            this.runtime = runtime;
        }

        [HttpGet]
        public async Microsoft.Coyote.Tasks.Task<ActionResult> DoSomething(string name)
        {
            var request = new RequestEvent<string, string>(name);
            ActorId id = runtime.CreateActor(typeof(ExampleHttpServer), request);
            var response = await request.Completed.Task;
            return new ActionResult<string>(response);
        }
    }
}
```

Note: make sure that all actors created in handling this http request either stick around to be reused on subsequent requests, or get Halted so they can be garbage collected.

If an unhandled exception happens in an Actor it will also be automatically halted, so if you want long running actors you might need to watch the OnFailure event on the IActorRuntime.  In that case you could create a new IActorRuntime and flush the old.  But it might be more efficient to monitor the [OnException](https://microsoft.github.io/coyote/learn/ref/Microsoft.Coyote.Actors/Actor/OnException) method on each Actor and the [OnHaltAsync](https://microsoft.github.io/coyote/learn/ref/Microsoft.Coyote.Actors/Actor/OnHaltAsync) method so you can  watch for these conditions and recover gracefully.

For a full ASP.NET example of this see [https://github.com/nanderto/FirstAspNetCoyote/](https://github.com/nanderto/FirstAspNetCoyote/).