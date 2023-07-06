Kubernetes webhooks play a crucial role in extending the capabilities and automation of Kubernetes clusters. Webhooks in Kubernetes are HTTP callbacks that allow external systems or applications to receive notifications and trigger actions in response to specific events or changes within the cluster. They provide a flexible and powerful mechanism for integrating custom logic and workflows into the Kubernetes ecosystem.

In this section, we will learn how to define a Kubernetes webhook using the operator-toolkit.

# Defining a new webhook

[Operator-SDK](https://sdk.operatorframework.io/) provides a considerable amount of boilerplate code, but it is possible to simplify the process to make it more akin to defining and registering controllers.

One essential aspect to discuss is the `Webhook` interface, which is defined as follows:

```go
type Webhook interface {
    Register(mgr ctrl.Manager, log *logr.Logger) error
}
```

To add a webhook to the manager, every webhook implementation requires a `Register` method. Here is an example of declaring the webhook struct and implementing the `Register` method:

```go
// Webhook describes the data structure for the author webhook
type Webhook struct {
    client client.Client
    log    logr.Logger
}

// Register registers the webhook with the passed manager and log.
func (w *Webhook) Register(mgr ctrl.Manager, log *logr.Logger) error {
    w.client = mgr.GetClient()
    w.log = log.WithName("bar")

    return ctrl.NewWebhookManagedBy(mgr).
        For(&v1alpha1.Bar{}).
        WithDefaulter(w).
        WithValidator(w).
        Complete()
}
```

Similar to the approach we saw in the controllers section, we define a new struct to encompass all the necessary resources. Then, within the `Register` method, we store the references and register the webhook. In this scenario, we utilize a `Defaulter` and a `Validator`. Additionally, we configure the webhook to listen for `Bar` resources.

## Implementing the interfaces

Since we plan to utilize a `Defaulter` and a `Validator`, it is crucial to implement all the required methods. Here is an example of how these methods would be implemented:

```go
// Default implements webhook.Defaulter so a webhook will be registered for the type.
func (w *Webhook) Default(ctx context.Context, obj runtime.Object) error {
	return nil
}

// ValidateCreate implements webhook.Validator so a webhook will be registered for the type.
func (w *Webhook) ValidateCreate(ctx context.Context, obj runtime.Object) error {
	return nil
}

// ValidateUpdate implements webhook.Validator so a webhook will be registered for the type.
func (w *Webhook) ValidateUpdate(ctx context.Context, oldObj, newObj runtime.Object) error {
	return nil
}

// ValidateDelete implements webhook.Validator so a webhook will be registered for the type.
func (w *Webhook) ValidateDelete(ctx context.Context, obj runtime.Object) error {
	return nil
}
```

## Registering the webhook

To register the webhook, we will utilize a code structure similar to the one used for registering a controller:

```go
err := SetupWebhooks(mgr, &bar.Webhook{})
if err != nil {
    setupLog.Error(err, "unable to setup controllers")
    os.Exit(1)
}
```

And with that, your webhook should now be fully functional!

## Directory structure

To maintain a concise and organized project structure, it is crucial to adhere to a clean directory layout. Here is a suggested directory structure for your project:

```
.
├── api
│   └── v1alpha1
│       ├── bar_types.go
│       └── webhooks
│           ├── bar
│           │   └── webhook.go
│           └── webhooks.go
└── main.go
```

The `webhooks.go` file will have a structure similar to that of the `controllers.go` file:

```go
// EnabledWebhooks is a slice containing references to all the webhooks that have to be registered
var EnabledWebhooks = []webhook.Webhook{
	&bar.Webhook{},
}
```


With that, the registration of the webhooks can be accomplished using the following approach:

```go
err = webhook.SetupWebhooks(mgr, webhooks.EnabledWebhooks...)
if err != nil {
    setupLog.Error(err, "unable to setup webhooks")
    os.Exit(1)
}
```

You can even use the exact same code in your webhook test suite.