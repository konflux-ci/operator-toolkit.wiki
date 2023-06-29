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

# Testing Prometheus metrics

When it comes to testing Prometheus metrics, it's no secret that the process can be quite challenging and time-consuming. However, in this chapter, we will introduce two functions that can help simplify the testing of histogram or counter metrics. Before diving into those functions, it is important to establish a consistent approach for defining metrics. This will ensure that our tests are cleaner and more streamlined.

## Defining our metrics

Suppose we have a custom resource definition (CRD) called `Foo`, and we want to include metrics for this resource. The first recommendation is to create a separate file called metrics/foo.go to house these metrics. Now, let's define our first metric within this file.

## Our first metric

To effectively test histogram and counter metrics, it is essential to declare meaningful variables that enable easy referencing during testing.

```go
FooDurationSeconds = prometheus.NewHistogramVec(
    fooDurationSecondsOpts,
    fooDurationSecondsLabels,
)
fooDurationSecondsLabels = []string{
    "bar",
    "baz",
    "qux",
}
fooDurationSecondsOpts = prometheus.HistogramOpts{
    Name:    "foo_duration_seconds",
    Help:    "How long in seconds a Foo takes to complete",
    Buckets: []float64{60, 150, 300, 450, 600, 750, 900, 1050, 1200, 1800, 3600},
}
```

In this case, we have made a modification by defining variables for the labels and opts instead of declaring them directly in the code. This allows us to access and use this information in the test for that metric.

## Initializing the metrics

Before we begin writing our test, we need to initialize the metrics. Let's assume we have a `RegisterFoo` function that adds an observation to our metric. We can use the following foundation code to start the test for that function:

```go
Context("When RegisterFoo is called", func() {
    BeforeEach(func() {
        initializeMetrics()
    })
})

initializeMetrics = func() {
    FooDurationSeconds.Reset()
}
```

It is important to emphasize that only the `Vec` functions (`NewCounterVec`, `NewHistogramVec`, `NewGaugeVec`) provide a `Reset` method. Therefore, it is recommended to use these functions even when not defining any label.

## Testing the metric

Finally, we can add our test.

```go
Context("When RegisterFoo is called", func() {
    var completionTime, startTime *metav1.Time

    BeforeEach(func() {
        initializeMetrics()

        completionTime = &metav1.Time{}
        startTime = &metav1.Time{Time: completionTime.Add(-60 * time.Second)}
    })

    It("adds an observation to FooDurationSeconds", func() {
        RegisterFoo(startTime, completionTime,
            fooDurationSecondsLabels[0],
            fooDurationSecondsLabels[1],
            fooDurationSecondsLabels[2],
        )
        Expect(testutil.CollectAndCompare(FooDurationSeconds,
            newHistogramReader(
                fooDurationSecondsOpts,
                fooDurationSecondsLabels,
                startTime, completionTime,
            ),
        )).To(Succeed())
    })
})

initializeMetrics = func() {
    FooDurationSeconds.Reset()
}
```

In this snippet, the label names themselves are passed as values, as if they were actual values. The operator-toolkit treats label names as values, eliminating the need to come up with separate values for them. The `newHistogramReader` function is then called to generate the expected data for the metric. This expected data is compared with the actual data stored within the `FooDurationSeconds` metric.

In case of using a counter metric, the code would be exactly the same, but we will use the `newCounterReader` function.