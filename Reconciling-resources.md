Before start introducing the concepts of helpers and adapters, let's talk briefly about the reconciliation loop.

# The reconciliation loop

Controllers are the core of Kubernetes, and of any operator. The job of a controller is to ensure that, for any given resources, the actual state  matches the desired one. The process of a controller taking the necessary actions to reach a desired state it's called reconciliation and it occurs in the reconciliation loop.

Each controller is responsible for managing a specific part of the cluster's behavior. The controller manager runs a control loop that allows each controller to run by invoking its Reconcile() method, which looks like the following:

```go
func (p *PodReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
  ...
}

```
Given that all the actions to reach an resource's desired state are going to run within the Reconcile function, it's extremely important to reduce the [spaguetti code](https://en.wikipedia.org/wiki/Spaghetti_code) and invest on writing easy to maintain code.

So, what's a good way to do this? A good pattern is to have idempotent subroutines. Each of the subroutines performs one of the actions the controller needs to take when a resources is created or when a resource changes.

# Writing an Adapter

Although there's nothing in operator-toolkit defining this name, `Adapter` is an important term wrapping up two helpers: Operations and results.

# Using the Handler

The operator-toolkit `Handler` is a function that runs within the `Reconcile` method and that will execute the `Operations` defined in the [Adapter](#writing-an-adapter).
