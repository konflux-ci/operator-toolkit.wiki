Welcome to operator-toolkit, a framework and a collection of helpers to construct Kubernetes operators.

# Getting started

Before using any of the solutions offered by operator-toolkit, you are going to need a Kubernetes operator.

If you already have and existing operator, you are good to go. If not, you can start by downloading [Operator-SDK](https://sdk.operatorframework.io/), an opensource toolkit that helps creating operators based on Go (language that we'll use), Ansible and Helm.

Once downloaded, follow their [quickstart](https://sdk.operatorframework.io/docs/building-operators/golang/quickstart/) to set everything up.

# Now what?

Your operator is up and running, so this is a good moment to start reading about helpers and adapters, the soul of operator-toolkit, which will allow you to have shorter and cleaner reconcile functions.