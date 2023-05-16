Before start introducing the concepts of helpers and adapters, let's talk briefly about the reconciliation loop.

# The reconciliation loop

Controllers are the core of Kubernetes, and of any operator. The job of a controller is to ensure that, for any given resources, the actual state  matches the desired one. The process of a controller taking the necessary actions to reach a desired state it's called reconciliation and it occurs in the reconciliation loop.

Each controller is responsible for managing a specific part of the cluster's behavior. The controller manager runs a control loop that allows each controller to run by invoking its Reconcile() method, which looks like the following:

```go
func (p *PodReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
  ...
}

```
Given that all the actions to reach a resource desired state are going to run within the Reconcile function, it's extremely important to reduce the [spaguetti code](https://en.wikipedia.org/wiki/Spaghetti_code) and invest on writing easy to maintain code.

So, what's a good way to do this? A good pattern is to have idempotent subroutines, or how they are called in this framework, `Operations` which is one of the pillars when writing adapters.
# Writing an Adapter

Although there's nothing in operator-toolkit defining this name, `Adapter` is an important term wrapping up two helpers: Operations and results.

## Operations

_**REWRITE**_
Each of the subroutines will perform one of the actions the controller needs to take when a resources is created or when a resource changes. In addition each of those subroutines is idempotent, checking if an action needs to be taken, and performing it when required. If that action has already been performed, the corresponding subroutine just does nothing.

## Results

Every operation will return a single result, but there are seven results than can be used within an operation. Those are:

| Result                   | Behavior |
| ------------------------ | -------- |
| ContinueProcessing       | Continue processing the rest of operations defined in the Handler. |
| Requeue                  | Requeue the request. |
| RequeueAfter             | Requeue the request after the specified delay. |
| RequeueOnErrorOrContinue | Requeue the request if something failed or continue processing the rest of operations. |
| RequeueOnErrorOrStop     | Requeue the request if something failed or stop the reconciliation, preventing the execution of the remaining operations. |
| RequeueWithError         | Requeue the request with the given error. |
| StopProcessing           | Stop the reconciliation, preventing the execution of the remaining operations. |

# Using the Handler

The operator-toolkit `Handler` is a function that runs within the `Reconcile` method and that will execute the `Operations` defined in the [Adapter](#writing-an-adapter).
