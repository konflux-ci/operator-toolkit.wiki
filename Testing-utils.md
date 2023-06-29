Writing tests is a critical aspect of developing an operator as it ensures the reliability and correctness of its functionality. To simplify this process, the operator-toolkit offers a set of utilities designed to assist developers in creating effective tests. These utilities can streamline the testing workflow by providing convenient functions and tools for common testing tasks.

# Using external CRDs

When setting up the [envtest](https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/envtest) Environment within a Ginkgo suite, the code snippet below is commonly used:

```go
testEnv = &envtest.Environment{
    CRDDirectoryPaths: []string{
        filepath.Join("..", "..", "config", "crd", "bases"),
    },
    ErrorIfCRDPathMissing: true,
}
```

To access external CRDs in addition to the ones defined within our operator, the operator-toolkit provides a convenient function called `GetRelativeDependencyPath`. This function relies on the dependencies specified in the `go.mod` file and enables us to reference those dependencies locally.

By utilizing `GetRelativeDependencyPath`, we can ensure that the necessary external CRDs are available for testing purposes. This approach is beneficial not only for local testing but also for upstream CI workflows.

```go
testEnv = &envtest.Environment{
    CRDDirectoryPaths: []string{
        filepath.Join("..", "..", "config", "crd", "bases"),
        filepath.Join(
            build.Default.GOPATH,
            "pkg", "mod", test.GetRelativeDependencyPath("tektoncd/pipeline"), "config",
        ),
    },
    ErrorIfCRDPathMissing: true,
}
```