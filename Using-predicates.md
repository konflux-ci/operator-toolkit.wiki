In the previous sections, we introduced the declaration of the `Register` function for a controller. The function had a structure similar to the following:

```go
func (c *Controller) Register(mgr ctrl.Manager, log *logr.Logger, cluster cluster.Cluster) error {
    return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Foo{}).
		Complete(r)
}
```

This Register function is responsible for reconciling any `Foo` resource. However, if we want to ignore status updates during reconciliation, we can utilize the [GenerationChangedPredicate](https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/predicate#GenerationChangedPredicate) predicate. This predicate allows us to filter out status updates and focus solely on handling changes in the resource's generation.

```go
func (c *Controller) Register(mgr ctrl.Manager, log *logr.Logger, cluster cluster.Cluster) error {
    return ctrl.NewControllerManagedBy(mgr).
		For(&v1alpha1.Foo{}, builder.WithPredicates(predicate.GenerationChangedPredicate{})).
		Complete(r)
}
```

The `GenerationChangedPredicate` is a highly valuable predicate and while [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime) offers other predicates to detect changes in annotations, labels, or resource versions, the list ends there.

Operator Toolkit extends this list by providing the following additional predicates:

| Predicate                              | Behaviour                                                                       |
|----------------------------------------|---------------------------------------------------------------------------------|
| `GenerationUnchangedPredicate`         | skip update events that have a change in the object's metadata.generation field |
| `GenerationUnchangedOnUpdatePredicate` | skip any event except updates                                                   |
| `IgnoreAllPredicate`                   | skip any kind of event                                                          |
| `NewObjectsPredicate`                  | Skip update events that have a change in the object's metadata.generation field |