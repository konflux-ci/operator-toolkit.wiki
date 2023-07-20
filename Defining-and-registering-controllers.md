A Kubernetes controller acts as a supervisor for a Kubernetes cluster, ensuring things are working as intended. It keeps track of the cluster's desired state and takes care of any necessary adjustments to maintain that state. This includes tasks like scaling applications, handling failures, and managing resources effectively. In simpler terms, it helps maintain order and harmony in the Kubernetes cluster.

A common use case for a Kubernetes controller is watching a resource.

When a controller watches a resource, it continuously monitors the state of that specific resource within the Kubernetes cluster. This resource could be a pod, deployment, service, or any other Kubernetes object. By watching a resource, the controller stays updated on any changes or events related to it. For example, if a new pod is created or an existing pod is deleted, the controller is notified and can take appropriate action based on the desired state. The controller might react to changes by performing various tasks, such as creating additional replicas of a deployment to meet increased demand, restarting failed pods, or updating load balancer configurations when services change.

# Defining a new controller

It's assumed that [Operator-SDK](https://sdk.operatorframework.io/) is used to create the operators, but other frameworks can be used. For this reason it's better to go directly to the framework documentation to learn how to create a controller. The Operator-SDK tutorial documents the needed steps to create a type and add a controller.

While [Operator-SDK](https://sdk.operatorframework.io/) is commonly used for creating operators, alternative frameworks are available. To learn how to create a controller, it is recommended to refer to the documentation of the specific framework. The [Operator-SDK tutorial](https://sdk.operatorframework.io/docs/building-operators/golang/tutorial/) provides detailed instructions on creating a type and adding a controller.

## The Controller interface

When defining a controller, there is one essential requirement: it must implement the `Reconciler` interface. In other words, it needs to provide a method that resembles the following:

```go
func (s *aUserDefinedStruct) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error)
```

Once you have that, the way you structure your code is entirely at your discretion.

Operator Toolkit takes a similar approach but utilizes the `Controller` interface. This interface mandates the definition of two methods. The first one is the `Reconcile` method shown above. In addition to this, a new function must be defined to register the controller, with the following signature:

```go
func (s *aUserDefinedStruct) Register(mgr ctrl.Manager, log *logr.Logger, cluster cluster.Cluster) error
```

Later in the text, you will find an [illustrative example](#illustrative-example-and-best-practices) demonstrating the content that should be included in this function. In a straightforward scenario, you would register the client and logger within the user-defined struct. Following that, you would proceed to watch for a specific resource.

## Registering the controller

Once the controller is defined, it needs to be registered. Operator Toolkit provides a function that accepts a list of controllers to be registered in the specified order. This function automatically invokes all the Register methods, simplifying the main.go file and reducing code duplication by handling errors collectively.

To register a controller, replace the boilerplate code in the main file with a call similar to this:

```go
err := SetupControllers(mgr, nil,
    &foo.Controller{},
    &bar.Controller{},
    ...,
)
if err != nil {
    setupLog.Error(err, "unable to setup controllers")
    os.Exit(1)
}
```

And that's about it. Once the operator is started, the controllers will be successfully registered, and they will begin watching the resources they manage.

## Indexing fields


In some cases, we may need to index certain fields. For instance, if we want to list and filter resources based on a field in their spec, that field needs to be cached.

While it's the developer's responsibility to perform this caching, Operator Toolkit simplifies the process by providing guidance on where to set up the cache and when to call it. This is achieved by implementing the CacheInitializer interface, which requires the existence of a `SetupCache` method. Its signature is as follows:

```go
SetupCache(mgr ctrl.Manager) error
```

Upon registering a controller, the `SetupControllers` function will automatically verify if it implements the `CacheInitializer` interface. If the interface is implemented, the `SetupCache` method will be called automatically before invoking the `Register` method.

# Illustrative example and best practices

In this example, we will explore how to structure the code for two Kubernetes controllers: one for managing the `Foo` resource and another for managing the `Bar` resource. Both controllers will be responsible for watching changes to their respective resources and performing necessary actions.

To begin, let's consider the code structure for the Foo controller. We will define a struct that implements the Reconciler interface, which includes the `Reconcile` function responsible for handling the reconciliation logic. Additionally, we can implement the `SetupCache` function from the `CacheInitializer` interface to index some of the resource's fields.

```go
package foo

type Controller struct {
    client client.Client
    log    *logr.Logger
}

func (c *Controller) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    ...
}

func (c *Controller) Register(mgr ctrl.Manager, log *logr.Logger, cluster cluster.Cluster) error {
    c.client = mgr.GetClient()
    c.log = log
    c.log.WithName("foo")

    return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Foo{}).
		Complete(c)
}

func (c *Controller) SetupCache(mgr ctrl.Manager) error {
    indexFunc := func(obj client.Object) []string {
        return []string{obj.(*v1alpha1.Foo).Spec.Bar}
    }

    return mgr.GetCache().IndexField(context.Background(), &v1alpha1.Foo{}, "spec.bar", indexFunc)
}

```

Next, let's move on to the `Bar` controller. Similarly, we will define a struct that implements the `Reconciler` interface, allowing us to customize the reconciliation logic specific to the `Bar` resource. No fields will be indexed for this resource.

```go
package bar

type Controller struct {
    client client.Client
    log    *logr.Logger
}

func (c *Controller) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    ...
}

func (c *Controller) Register(mgr ctrl.Manager, log *logr.Logger, cluster cluster.Cluster) error {
    c.client = mgr.GetClient()
    c.log = log
    c.log.WithName("bar")

    return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Bar{}).
		Complete(c)
}
```

To improve code organization, it is recommended to separate the controller logic into separate files or packages. This way, each controller has its dedicated file or package containing the necessary functions and methods. Additionally, consider using clear and descriptive names for files, packages, and functions to enhance code readability and maintainability. As an example, our file structure could look like this:

```
.
├── api
│   └── v1alpha1
│       ├── bar_type.go
│       └── foo_type.go
├── controllers
│   ├── bar
│   │   ├── adapter.go
│   │   └── controller.go
│   ├── controllers.go
│   └── foo
│       ├── adapter.go
│       └── controller.go
└── main.go
```

The controllers.go file, while not mandatory, can include a variable that defines the controllers to be registered.

```go
import (
    ...
    "github.com/redhat-appstudio/operator-toolkit/controller"
    ...
)

var EnabledControllers = []controller.Controller{
    &bar.Controller{},
    &foo.Controller{},
} 
```

This way, the `main.go` file will only need to reference the variable when registering the controllers, allowing to enable or disable controllers without modifying the main file.

```go
import (
    ...
    "github.com/redhat-appstudio/operator-toolkit/controller"
    ...
)

func main() {
    err := controller.SetupControllers(mgr, nil, controllers.EnabledControllers...)
    if err != nil {
        setupLog.Error(err, "unable to setup controllers")
        os.Exit(1)
    }
}
```

By following these recommendations and structuring the code in a modular and organized manner, you can effectively manage the `Foo` and `Bar` resources using their respective controllers.

In the next chapter, [Reconciling resources](https://github.com/davidmogar/operator-toolkit/wiki/Reconciling-resources), we will delve into different approaches for efficiently managing the code related to resource reconciliation.