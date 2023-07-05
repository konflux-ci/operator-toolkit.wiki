When it comes to writing an operator, one of the most frequent tasks is retrieving resources from the cluster. This is often done at the start of the reconcile function to obtain the specific resource that requires reconciliation. However, in terms of what the operator-toolkit can provide in this aspect, the truth is that it offers nothing. At least when it comes to code...

# Defining a loader

Every operator will require the loading of various resources, and there is not much code that can be shared among them. However, we can establish some best practices to simplify the resource loading process. Furthermore, we can define a loader that facilitates testing operations, especially when dealing with a cache.

To begin, we can define the foundational structure in a file named loader/loader.go:

```go
package loader

import (
    "context"
    "k8s.io/apimachinery/pkg/types"
    "sigs.k8s.io/controller-runtime/pkg/client"
)

type ObjectLoader interface {}

type loader struct{}

func NewLoader() ObjectLoader {
    return &loader{}
}

// getObject loads an object from the cluster. This is a generic function that requires the object to be passed as an
// argument. The object is modified during the invocation.
func getObject(name, namespace string, cli client.Client, ctx context.Context, object client.Object) error {
    return cli.Get(ctx, types.NamespacedName{
        Name:      name,
        Namespace: namespace,
    }, object)
}
```

Let's delve into each section of this file. Firstly, we have an interface. It serves as the blueprint for our adapter, where we define all the different load methods that will be supported. Secondly, we define a loader that acts as the receiver for our loader methods. Lastly, we have a getObject function that is utilized in the fundamental loader functions.

Seems confusing, right? To clarify, let's enhance this file by adding a couple of methods:

```go
...

type ObjectLoader interface {
    GetBars(ctx context.Context, cli client.Client, foo *v1alpha1.Foo) ([]v1alpha1.Bar, error)
    GetFoo(ctx context.Context, cli client.Client, name, namespace string) (*v1alpha1.Foo, error)
}

...

// GetBars loads the list of Bar resources associated with the Foo resource passed as a parameter.
func (l *loader) GetBars(ctx context.Context, cli client.Client, foo *v1alpha1.Foo) ([]v1alpha1.Bar, error) {
    bars := &v1alpha1.BarList{}

    err := cli.List(ctx, bars,
        client.InNamespace(foo.Namespace),
        client.MatchingFields{"spec.foo": foo.Name}
    )
    
    if err != nil {
        return nil, err
    }

    return bars.Items, nil
}

// GetFoo returns the Foo resource with the given name and namespace.
func (l *loader) GetFoo(ctx context.Context, cli client.Client, name, namespace string) (*v1alpha1.Foo, error) {
    foo := &v1alpha1.Foo{}
    return foo, getObject(name, namespace, cli, ctx, foo)
}
```

Now, the loader is becoming more valuable. Our interface includes the function signatures for the two supported loader methods. Additionally, we have their implementations. `GetBars` retrieves all the `Bar` resources whose `spec.foo` field contains the name of the `Foo` resource passed as a parameter. On the other hand, `GetFoo` loads a `Foo` resource with the provided name and namespace. These functions prove to be quite convenient.

# Integrating the loader into our adapter

To utilize the newly implemented loader, we need to make some modifications to our adapter and controller. Let's begin with the adapter.

## Modifying the adapter

Since we will be using a loader, our adapter struct should maintain a reference to it:

```go
type adapter struct {
    ...
    loader loader.ObjectLoader
    ...
}

// NewAdapter creates and returns an Adapter instance.
func NewAdapter(ctx context.Context, client client.Client, bar *v1alpha1.Bar, loader loader.ObjectLoader, logger *logr.Logger) *adapter {
    return &adapter{
        ...
        loader: loader,
        ...
    }
}
```

Once this is done, our operations can make use of the loader in the following manner:

```go
func (a *adapter) EnsureOwnerReferenceIsSet() (controller.OperationResult, error) {
    foo, err := a.loader.GetFoo(a.ctx, a.client, a.bar.Spec.Foo, a.bar.Namespace)
    if err != nil {
        return controller.RequeueWithError(err)
    }
    ...
}
```

## Modifying the controller

The modification in the controller is relatively straightforward. We simply need to provide a new instance of the loader when creating the adapter in the `Reconcile` function.

```go
func (c *Controller) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    ...
    adapter := NewAdapter(ctx, c.client, bar, loader.NewLoader(), &logger)
    ...
}
```

# Integrating the loader with webhooks

The loader can also be utilized in webhooks, given that they are defined in the manner specified in the Wiki, particularly with regard to the directory structure.

Let's see an example:

```go
type Webhook struct {
    ...
    loader loader.ObjectLoader
    ...
}

// Register registers the webhook with the passed manager and log.
func (w *Webhook) Register(mgr ctrl.Manager, log *logr.Logger) error {
    ...
    w.loader = loader.NewLoader()
    ...
}

func (w *Webhook) ValidateCreate(ctx context.Context, obj runtime.Object) error {
    bar := obj.(*v1alpha1.Bar)

    _, err := w.loader.GetFoo(ctx, w.client, bar.Spec.Foo, bar.Namespace)
    ...
}
```

Similar to what we did previously, we should store a reference to a loader when we register the webhook. After that, the loader can then be utilized from any webhook method as needed.


# Mocking loader functions

Testing code that relies on a cache can be challenging since it often requires waiting for the cache to synchronize. Furthermore, there are cases when using a mock instead of a real resource is preferable. To address this, we can introduce a new type of loader called the Mock loader.

## The Mock loader

This loader, which would be defined in `loader/loader_mock.go`, implements the same `ObjectLoader` interface but alters the implementation of its methods. Let's take a look at how it would appear:

```go
package loader

import (
    "context"
    "sigs.k8s.io/controller-runtime/pkg/client"
    ...
)

type (
    contextKey int
    MockData   struct {
        ContextKey contextKey
        Err        error
        Resource   any
    }
    mockLoader struct {
        loader ObjectLoader
    }
)

const (
    FooContextKey  contextKey = iota
    BarsContextKey contextKey = iota
)

func GetMockedContext(ctx context.Context, data []MockData) context.Context {
    for _, mockData := range data {
        ctx = context.WithValue(ctx, mockData.ContextKey, mockData)
    }

    return ctx
}

func NewMockLoader() ObjectLoader {
    return &mockLoader{
        loader: NewLoader(),
    }
}

// getMockedResourceAndErrorFromContext returns the mocked data found in the context passed as an argument. The data is
// to be found in the contextDataKey key. If not there, a panic will be raised.
func getMockedResourceAndErrorFromContext[T any](ctx context.Context, contextKey contextKey, _ T) (T, error) {
    var resource T
    var err error

    value := ctx.Value(contextKey)
    if value == nil {
        panic("Mocked data not found in the context")
    }

    data, _ := value.(MockData)

    if data.Resource != nil {
        resource = data.Resource.(T)
    }

    if data.Err != nil {
        err = data.Err
    }

    return resource, err
}

// GetBars returns the resource and error passed as values of the context.
func (l *mockloader) GetBars(ctx context.Context, cli client.Client, foo *v1alpha1.Foo) ([]v1alpha1.Bar, error) {
    if ctx.Value(BarsContextKey) == nil {
        return l.loader.GetBars(ctx, cli, foo)
    }
    return getMockedResourceAndErrorFromContext(ctx, BarsContextKey, []v1alpha1.Bar{})
}

// GetFoo returns the resource and error passed as values of the context.
func (l *mockloader) GetFoo(ctx context.Context, cli client.Client, name, namespace string) (*v1alpha1.Foo, error) {
    if ctx.Value(FooContextKey) == nil {
        return l.loader.GetFoo(ctx, cli, name, namespace)
    }
    return getMockedResourceAndErrorFromContext(ctx, FooContextKey, &v1alpha1.Foo{})
}
```

These methods function in the following manner:
- If a context key for a specific method exists, the mocked data (resource and error) are returned.
- If no context key is found, the actual method from the real loader is invoked. This allows us to combine both mocked and unmocked loader method calls.

## Using the Mock loader

Okay, let's assume that we are using the Ginkgo testing framework and we want to implement a test for the `EnsureOwnerReferenceIsSet` operation in the adapter. This operation makes a call to `GetFoo`, but let's imagine that we want to mock its return. In such a case, we could do something like the following:

```go
    Context("When EnsureOwnerReferenceIsSet is called", func() {
        var adapter *Adapter

        BeforeEach(func() {
            adapter = NewAdapter(ctx, k8sClient, bar, loader.NewMockLoader(), &ctrl.Log)
        })

        It("should set the owner reference", func() {
            adapter.ctx = loader.GetMockedContext(ctx, []loader.MockData{
                {
                    ContextKey: loader.GetFooContextKey,
                    Resource: &v1alpha1.Foo{
                        ... 
                    },
                },
        })
    })
```

So, what's happening here? Essentially, we are generating a new context that modifies the context used by the adapter. This new context is the same one received by the loader methods when they are invoked. Within this updated context, we set new `MockData`, specifically a single item. This item sets the context key for the `GetFoo` method along with a corresponding resource. Since we passed a Mock loader to the adapter in the `BeforeEach` block, this resource will be returned when `GetFoo` is called.

